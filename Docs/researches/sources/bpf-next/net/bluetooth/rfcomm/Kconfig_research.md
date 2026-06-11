# Research: sources/bpf-next/net/bluetooth/rfcomm/Kconfig

Source group: `group-004036-4877eefddf33`
Grouped report: `Docs/researches/groups/group-004036-4877eefddf33_research.md`

## `sources/bpf-next/net/bluetooth/rfcomm/Kconfig`
Purpose: Kconfig entries for the RFCOMM protocol stack and its optional TTY emulation layer.

Important symbols/configuration:
- `CONFIG_BT_RFCOMM`: tristate, depends on `BT_BREDR`.
- `CONFIG_BT_RFCOMM_TTY`: bool, depends on `BT_RFCOMM` and `TTY`.

Dependencies/integration:
- Controls whether `rfcomm.o` is built at all and whether `tty.o` is linked into it.

Risks:
- TTY emulation is gated separately; code paths in `sock.c` already branch on `CONFIG_BT_RFCOMM_TTY`.

Study notes:
- This is the build-time feature switch for the entire RFCOMM subset in this manifest.
