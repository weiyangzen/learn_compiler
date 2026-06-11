# Research: sources/binutils-gdb/sim/frv/cache.h

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/frv/cache.h`
- Purpose: public type/macro/API definition for the FR-V cache subsystem.
- Important symbols/config: request-kind enums, `FRV_CACHE_REQUEST`, pipeline/status structs, `FRV_CACHE_TAG`, `FRV_CACHE`, helper macros (`CACHE_TAG`, `CACHE_ADDRESS_TAG`, `CACHE_RETURN_DATA`, `DATA_CROSSES_CACHE_LINE`), and prototypes for both immediate and cycle-accurate cache APIs.
- Dependencies/integration: assumes GNU sim scalar types (`SI`, `USI`, `SIM_CPU`) and target/host endian conversion macros (`T2H_*`).
- Risks: macros assume power-of-two cache dimensions and may evaluate arguments more than once; callers must respect cache-line alignment and buffer-validity contracts.
- Study notes: the header cleanly separates synchronous cache operations from queued/pipelined request APIs.
