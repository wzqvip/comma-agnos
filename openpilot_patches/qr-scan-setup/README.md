# QR code input in setup

AGNOS's setup, reset and updater are built from openpilot (`openpilot/system/ui/`) and shipped here as
`userspace/root/usr/comma/agnos-apps.tar.xz`. These patches add QR code input to the comma four setup:

- **Wi-Fi**: a "scan wi-fi QR code" card on the network page reads `WIFI:T:...;S:...;P:...;;` codes and connects.
- **Software**: the custom software URL keyboard shows a QR code button where backspace goes while nothing is
  typed; tapping it opens the scanner. Installer URLs, `user/branch`, and GitHub branch links
  (`github.com/<owner>/<repo>/tree/<branch>`) work. A GitHub link installs through
  `installer.comma.ai/<owner>/<branch>` when `github.com/<owner>/openpilot` redirects to that repo, as it does
  for forks renamed from openpilot (sunnypilot, FrogPilot, dragonpilot).

Setup scans with the cabin camera, like openpilot's eSIM scanner. openpilot isn't installed yet during setup,
so setup starts the `camerad` bundled in `agnos-apps` while a scanner is open.

Phones show Wi-Fi codes differently:
- Motorola: a standard square QR code.
- Google Pixel: the default Share Wi-Fi code is stylized (ring-and-dot finders, dot and pill modules).
  The decoder (`openpilot/common/qrcode.py`) retries such codes with looser finder matching and
  darkest-point module sampling.

## Base

openpilot `5df3948` (release: openpilot 1.0). Branch `qr-scan-setup`.

## Rebuild `agnos-apps.tar.xz`

On a comma four running AGNOS 20.8, in an openpilot checkout of that base with these patches applied:

```sh
git am /path/to/comma-agnos/openpilot_patches/qr-scan-setup/*.patch
scons -j6 msgq_repo openpilot/common openpilot/cereal openpilot/system/camerad/camerad
tools/release/pack.sh /data/tmp/pack_out   # about 20 minutes on the device
tar -C /data/tmp/pack_out -cJf agnos-apps.tar.xz agnos-apps
```

`pack.sh` bundles `msgq` and, where it was built (comma devices only), `camerad`. Keep `XDG_CACHE_HOME` and
`TMPDIR` on `/data`: AGNOS's `/home` and `/tmp` are too small.

## Testing on a PC

```sh
CAMERAD="python -m openpilot.system.ui.lib.tests.fake_qr_camerad 'WIFI:T:WPA;S:test;P:password1;;'" \
  python openpilot/system/ui/setup.py
```

`fake_qr_camerad` publishes a QR code as the cabin camera over VisionIPC. On a PC the Wi-Fi page drives the
PC's own NetworkManager: a scanned Wi-Fi code really connects it.
