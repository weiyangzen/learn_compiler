# Research: sources/bpf-next/tools/usb/hcd-tests.sh

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/hcd-tests.sh`
**Purpose:** long-running shell driver for `testusb`, cycling through usbtest cases to stress HCD behavior. **Important symbols:** `TYPES`, `COUNT`, `BUFLEN`, `do_test()`, `check_config()`, infinite `while : true` loop with per-test tuning. **Dependencies/integration:** assumes local `./testusb`, usbtest-capable firmware/configurations, and optional `DEVICE` env var. **Risks/study notes:** shebang is `/bin/sh` but the script uses `declare -i`, which is not POSIX; it loops forever and exits on first failure, so it is a stress harness, not a summary runner.
