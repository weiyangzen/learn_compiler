# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7763.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7763.c`
- SH7763 mostly uses generic CPG clock init (`cpg_clk_init`) and publishes subtype-specific clock ops via `arch_init_clk_ops()`, then adds an extra derived `shyway` clock registered as an on-chip clock. `followparent_recalc` is used for CPU clock.
- Integration is split between generic CPG setup and this file’s lookup table. Risk is that it assumes `"master_clk"` already exists and is retrievable during `arch_clk_init()`.
