# Research: sources/binutils-gdb/sim/bfin/dv-bfin_pfmon.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_pfmon.c`
Very small performance monitor model: just `PFCTL`, `PFCNTR0`, and `PFCNTR1` as read/write MMRs. It integrates as a placeholder core peripheral but does not count anything or react to CPU events. Study note: useful only for software that expects the registers to exist.
