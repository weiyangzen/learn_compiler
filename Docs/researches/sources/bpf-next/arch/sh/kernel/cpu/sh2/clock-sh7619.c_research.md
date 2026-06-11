# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2/clock-sh7619.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2/clock-sh7619.c`
SH7619 clock-ops implementation. It derives master/module/bus/cpu clock rates from `FREQCR` and mode pins, installs four `sh_clk_ops` tables via `arch_init_clk_ops()`, and hard-fails with `BUG_ON(!pll2_mult)` if mode-pin decoding did not yield a supported multiplier.
