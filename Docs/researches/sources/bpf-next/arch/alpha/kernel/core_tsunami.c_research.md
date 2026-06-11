# Research: sources/bpf-next/arch/alpha/kernel/core_tsunami.c

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/kernel/core_tsunami.c`
- Purpose: supports Tsunami/Typhoon systems with per-pchip hose init, config-space ops, DMA windows, direct `ioportmap/ioremap`, and machine-check clearing.
- Dependencies/integration/risk/study notes: depends on pchip/cchip CSR layouts, SG arenas, optional NXM probing code, and VGA hose selection. Study note: `align_entry` comments show real device quirks drove DMA setup; the implementation is simpler than Marvel/Titan but still hardware-specific.
