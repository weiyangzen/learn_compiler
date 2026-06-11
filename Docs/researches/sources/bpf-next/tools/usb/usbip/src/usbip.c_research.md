# Research: sources/bpf-next/tools/usb/usbip/src/usbip.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/src/usbip.c`
**Purpose:** top-level `usbip` CLI dispatcher. **Important symbols:** `struct command`, `cmds[]`, global option parsing for `--debug`, `--log`, `--tcp-port`, helpers `usbip_help()` and `usbip_version()`. **Dependencies/integration:** hands off to subcommand implementations declared in `usbip.h`. **Risks/study notes:** centralized dispatch is straightforward; global logging/port side effects happen before subcommand selection.
