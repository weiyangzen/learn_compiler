# Research: sources/bpf-next/arch/mips/ingenic/Kconfig

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/ingenic/Kconfig`
- Purpose: Kconfig menu for Ingenic SoC/board selection.
- Important symbols/config: machine choice entries such as `INGENIC_GENERIC_BOARD`, `JZ4740_QI_LB60`, `JZ4780_CI20`, `X1830_CU1830_NEO`; SoC capability configs like `MACH_JZ4770`, `MACH_X1000`.
- Dependencies/integration: uses `select` to pull CPU generation (`SYS_HAS_CPU_MIPS32_R1/R2`), cache, and highmem support based on board/SoC.
- Risks/study notes: board symbols imply SoC symbols indirectly; configuration review should track `select` chains, not just visible prompts.
