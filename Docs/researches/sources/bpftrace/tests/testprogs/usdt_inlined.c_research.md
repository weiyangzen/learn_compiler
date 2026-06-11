# Research: sources/bpftrace/tests/testprogs/usdt_inlined.c

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/usdt_inlined.c`
Purpose: USDT probes inside always-inlined functions and wrappers. Important symbols: `myclock(int probe_num)`, `mywrapper_inlined()`, `mywrapper()`, and loop emitting probe numbers `999` and `100`. Integration role: tests USDT site discovery and argument capture in inlined code paths.
