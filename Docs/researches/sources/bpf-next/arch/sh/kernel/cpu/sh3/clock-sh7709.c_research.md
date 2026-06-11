# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/clock-sh7709.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/clock-sh7709.c`
- SH7709 clock ops; mostly like SH7706, but `bus_clk_recalc()` has a special `0x0080` check and multiplies by `stc_multipliers[idx]` instead of dividing. This is the standout semantic difference.
- Integration remains the shared `arch_init_clk_ops()` hook. Study note: this file is a good reference for subtype-specific FRQCR quirks that cannot be abstracted by the generic SH3 backend.
