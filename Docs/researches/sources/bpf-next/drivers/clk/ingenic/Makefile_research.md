# Research: sources/bpf-next/drivers/clk/ingenic/Makefile

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/ingenic/Makefile`
- Makefile glue mapping Kconfig selections to objects: shared `cgu.o pm.o`, one object per SoC CGU table, and standalone `tcu.o`.
- Integration note: the common CGU runtime is only linked when `CONFIG_INGENIC_CGU_COMMON` is set, while the TCU driver is independent; this file is the build boundary between descriptor-only SoC files and shared implementation.
