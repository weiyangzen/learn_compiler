# Research: sources/bpf-next/drivers/usb/fotg210/Makefile

Source group: `group-003412-80c6ed1359e2`
Grouped report: `Docs/researches/groups/group-003412-80c6ed1359e2_research.md`

## `sources/bpf-next/drivers/usb/fotg210/Makefile`
- Purpose: object composition for the FOTG210 driver family.
- Important symbols/configuration: base `fotg210.o` always includes `fotg210-core.o`; host and UDC pieces are conditionally appended via `CONFIG_USB_FOTG210_HCD` and `CONFIG_USB_FOTG210_UDC`.
- Dependencies: the Kconfig symbols above.
- Integration role: shows the dual-role wrapper is always present, with role-specific logic linked in as configured.
- Risks: none in logic; useful mainly to identify file ownership boundaries.
- Study notes: this layout implies probe-time dispatch in `fotg210-core.c`, not separate platform drivers for host vs gadget.
