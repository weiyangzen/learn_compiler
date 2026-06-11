# Research: sources/bpftrace/tests/testlibs/usdt_tp.c

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testlibs/usdt_tp.c`
Purpose: shared-library USDT probe emitter. Important symbols: `myclock()` emits two `tracetestlib:lib_probe_1` probes and one `tracetestlib2:lib_probe_2` probe using `USDT(...)`. Dependencies/integration: linked into test programs to validate library-based USDT discovery and multiple locations/providers.
