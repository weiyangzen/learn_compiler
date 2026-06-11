# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/clock-sh7712.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/clock-sh7712.c`
- SH7712 clock support with a split model: `multipliers[]` for master clock and `divisors[]` for module/CPU clocks. It exposes only three ops, so there is no separate bus clock handler here.
- Integration detail: callers must request only valid indices because `arch_init_clk_ops()` publishes a shorter op table than other subtypes. That reduced ABI surface is the main compatibility point to remember.
