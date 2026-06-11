# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2a/clock-sh7203.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/clock-sh7203.c`
Clock backend for SH7203/SH7263. Master rate is PLL1×PLL2 over the parent; module and bus clocks divide off `FREQCR`, with bus using `pfc_divisors[idx-2]`, so valid register encodings matter. Study note: the divisor indexing assumes only supported `FREQCR` values occur.
