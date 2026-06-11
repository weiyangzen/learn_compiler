# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7723.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7723.c`
- SH7723 clock tree is more extensive: many `HWBLK_*` MSTP gates, dual TMUs, six SCIF clocks, IRDA/SIUA/SIUB reparented dividers, and a `MERAM` gate. PLL parent selection is the same DLL vs EXTAL autodetect pattern.
- Integration is again lookup-driven. Main risk is scale: the large `mstp_clks[]` and `lookups[]` tables must stay in sync with external driver naming conventions.
