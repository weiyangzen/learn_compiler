# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2a/clock-sh7201.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/clock-sh7201.c`
Clock-rate derivation for SH7201. It uses `FREQCR` plus mode-pin-derived `pll2_mult` to define master/module/bus/cpu recalc ops; unlike generic CPG init, this backend fully overrides `arch_init_clk_ops()` for the subtype.
