# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2a/clock-sh7206.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/clock-sh7206.c`
Clock backend for SH7206/MX-G-style dividers. It computes master/bus/cpu/module rates from `FREQCR` and a mode-pin-decoded `pll2_mult`; unsupported pin combinations leave `pll2_mult` unset, so correctness relies on board strap validity.
