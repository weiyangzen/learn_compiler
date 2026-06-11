# Research: sources/bpf-next/arch/sh/mm/Makefile

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/Makefile`
- Purpose: selects SH MM objects by CPU family and config.
- Important symbols/config: core objects plus cache implementations, MMU/NOMMU split, debugfs features, TLB backends, hugepage/PMB/NUMA/ioremap_fixed/uncached/sram support.
- Dependencies/integration: build-time dispatch layer for the entire arch/sh MM subsystem.
- Risks/study notes: `mmu-y` starts with `nommu.o extable_32.o`, then `CONFIG_MMU` overrides with a different set; debugfs/TLB objects are family-gated.
