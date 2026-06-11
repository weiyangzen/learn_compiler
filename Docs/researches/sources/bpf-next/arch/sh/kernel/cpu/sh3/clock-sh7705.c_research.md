# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/clock-sh7705.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/clock-sh7705.c`
- SH7705-specific clock parser using the same divisor tables as generic SH-3 but a different `FRQCR` layout. The four ops mirror master/module/bus/CPU recalculation paths.
- Integration is via the same `arch_init_clk_ops()` ABI, selected by the SH3 `Makefile`. Main study note is that only bit extraction changes, not the framework contract.
