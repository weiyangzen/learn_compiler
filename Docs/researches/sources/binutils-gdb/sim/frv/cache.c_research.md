# Research: sources/binutils-gdb/sim/frv/cache.c

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/frv/cache.c`
- Purpose: substantial FR-V cache model implementing both immediate and cycle-accurate cache behavior, including set/way/tag storage, LRU replacement, line locking, preload/invalidate/flush, write-through vs copy-back behavior, return buffers, WAR/ARS staging, and dual cache pipelines.
- Important symbols/config: `frv_cache_init`, `frv_cache_reconfigure`, `frv_cache_{read,write,preload,unlock,invalidate}`, request APIs (`frv_cache_request_*`), `frv_cache_run`; helpers like `non_cache_access`, `get_tag`, `find_or_retrieve_cache_line`, `address_interference`, and arbitration/pipeline movement routines.
- Dependencies/integration: depends on FR-V CPU register macros (`GET_HSR0`, `GET_IHSR8`, etc.), simulator core memory/profiling APIs, `cache.h`, and machine type from `STATE_ARCHITECTURE(sd)->mach`; this is a reusable microarchitectural subsystem, not just an ISA decoder helper.
- Risks: very stateful and subtle; several latency-return paths are still marked “TODO” and currently return fixed values; linked-list/free-chain management is manual; correctness depends on many policy branches around locked lines, non-cache regions, and copy-back/write-through mode.
- Study notes: machine type materially changes default cache geometry and RAM/non-cache windows; passive reads intentionally preserve hit/miss statistics; WAR/ARS logic is the key path to understand for the cycle-accurate mode.
