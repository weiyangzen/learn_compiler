# Research: sources/bpf-next/net/bluetooth/rfcomm/Makefile

Source group: `group-004036-4877eefddf33`
Grouped report: `Docs/researches/groups/group-004036-4877eefddf33_research.md`

## `sources/bpf-next/net/bluetooth/rfcomm/Makefile`
Purpose: build recipe for the RFCOMM kernel object.

Important symbols/configuration:
- `obj-$(CONFIG_BT_RFCOMM) += rfcomm.o`
- `rfcomm-y := core.o sock.o`
- `rfcomm-$(CONFIG_BT_RFCOMM_TTY) += tty.o`

Dependencies/integration:
- Produces a single composite `rfcomm.o` from protocol core, socket layer, and optionally TTY glue.

Risks:
- Tight object composition means internal symbols can stay non-exported/static across these translation units only if declared appropriately in shared headers.

Study notes:
- TTY support is not a separate module; it is conditionally linked into the same RFCOMM object.
