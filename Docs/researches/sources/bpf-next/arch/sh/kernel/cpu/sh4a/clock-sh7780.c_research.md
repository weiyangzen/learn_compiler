# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7780.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7780.c`
- SH7780 similarly exports subtype-specific clock ops and additionally registers a `shyway` on-chip clock derived from `FRQCR` `cfc_divisors`. `arch_clk_init()` depends on `cpg_clk_init()` and a preexisting `"master_clk"`.
- Integration role is hybrid: generic CPG framework plus one extra named lookup. Main risk is hidden dependency ordering around `clk_get(NULL, "master_clk")`.
