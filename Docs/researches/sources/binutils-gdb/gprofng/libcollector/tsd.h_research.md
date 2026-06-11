# Research: sources/binutils-gdb/gprofng/libcollector/tsd.h

Source group: `group-000462-59448436e022`
Grouped report: `Docs/researches/groups/group-000462-59448436e022_research.md`

## `sources/binutils-gdb/gprofng/libcollector/tsd.h`
- Purpose: declares the TSD subsystem API and documents intended lifecycle/MT behavior.
- Important symbols: `COLLECTOR_TSD_INVALID_KEY`, initialization/finalization APIs, fork-child cleanup, key creation, and keyed lookup.
- Dependencies/configuration: exposes `size_t`-based key allocation and optional `init`/`fini` callback parameters, though the current implementation does not honor those callbacks.
- Integration role: acts as the contract for collector modules that need per-thread state without using raw pthread APIs directly.
- Risks: the comments promise behaviors (`tsd_allocate`, callbacks) that are only partially implemented in `tsd.c`, so readers should treat the header as aspirational in those areas.
- Study notes: the fork-child cleanup entry point matters because several tracing modules fork and must reset inherited pthread-key state.
