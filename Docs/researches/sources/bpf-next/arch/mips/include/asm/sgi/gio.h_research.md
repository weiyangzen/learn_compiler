# Research: sources/bpf-next/arch/mips/include/asm/sgi/gio.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/sgi/gio.h`
- Purpose: SGI GIO bus address-map and ID-format definitions.
- Key symbols: ID helpers `GIO_ID`, `GIO_REV`, `GIO_64BIT_IFACE`, `GIO_ROM_PRESENT`, vendor extraction, and slot base addresses `GIO_SLOT_*_BASE`.
- Dependencies/integration/risk: consumed by SGI bus probing/slot drivers. Study note: comments are valuable here because they document the bus-space layout and the mixed 8-bit/32-bit ID scheme.
