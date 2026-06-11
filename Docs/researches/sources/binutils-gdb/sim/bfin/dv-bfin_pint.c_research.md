# Research: sources/binutils-gdb/sim/bfin/dv-bfin_pint.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_pint.c`
Pin-interrupt controller skeleton with indirect `mask`, `edge`, and `invert` state plus a very large static port surface for `piq0..31` across eight bmaps. It initializes `assign` by bus number and supports register reads/writes, but `bfin_pint_port_event()` is still `TODO`, so incoming pin activity never drives `request`, `pinstate`, or `latch` behavior. The main integration gap is therefore obvious: the port map exists, but the event path is unfinished.
