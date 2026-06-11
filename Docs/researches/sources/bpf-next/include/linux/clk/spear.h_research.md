# Research: sources/bpf-next/include/linux/clk/spear.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/clk/spear.h`
- Purpose: ST SPEAr family clock init declarations.
- Important symbols/configuration: `spear3xx_clk_init()`, `spear6xx_clk_init()`, `spear1310_clk_init()`, `spear1340_clk_init()`, each `__init` where applicable and Kconfig-gated per family.
- Dependencies: SoC-family Kconfig symbols and MMIO bases.
- Integration role: early platform code calls the relevant init helper for the active SPEAr SoC.
- Risks: disabled configs silently compile to empty inline functions; signatures differ by SoC, so generic call sites must already know the exact family.
- Study notes: this header is purely platform bootstrap plumbing.
