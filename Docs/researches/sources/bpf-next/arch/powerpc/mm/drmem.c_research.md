# Research: sources/bpf-next/arch/powerpc/mm/drmem.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/drmem.c`
- Purpose: dynamic reconfiguration memory (DRMEM) parsing, in-memory LMB tracking, and device-tree property regeneration/update.
- Important symbols/config: `drmem_info`, `drmem_update_dt()`, `walk_drmem_lmbs*()`, `drmem_update_lmbs()`, `drmem_init()`. Supports both `ibm,dynamic-memory` v1 and `ibm,dynamic-memory-v2`.
- Dependencies/integration: consumes OF flat-tree and live-tree APIs, keeps LMB metadata for hotplug/reconfiguration, and uses an `in_drmem_update` guard to avoid self-triggered DT notifier loops.
- Risks: property cloning and v1/v2 conversion must preserve exact cell layout; off-by-one errors in grouped v2 `seq_lmbs` handling would corrupt firmware-visible state.
- Study notes: read this as two mirrored directions: parse DT into `drmem_info`, then serialize `drmem_info` back into DT.
