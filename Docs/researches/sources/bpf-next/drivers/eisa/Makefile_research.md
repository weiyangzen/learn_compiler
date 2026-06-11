# Research: sources/bpf-next/drivers/eisa/Makefile

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/eisa/Makefile`
- Purpose: build rules for the EISA core, bridge, virtual root, and generated name database.
- Important symbols/config: `always-$(CONFIG_EISA) += devlist.h` forces generation; `obj-$(CONFIG_EISA)` builds `eisa-bus.o`; `obj-${CONFIG_EISA_PCI_EISA}` and `obj-${CONFIG_EISA_VIRTUAL_ROOT}` add the bridge/root helpers.
- Integration/deps: `devlist.h` is generated from `eisa.ids` with a `sed` transform into `EISA_DEVINFO(...)` entries and included by `eisa-bus.c`.
- Risks/study notes: `virtual_root.o` is intentionally linked last because initialization order matters for root registration arbitration.
