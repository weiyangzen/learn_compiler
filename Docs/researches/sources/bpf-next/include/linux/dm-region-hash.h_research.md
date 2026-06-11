# Research: sources/bpf-next/include/linux/dm-region-hash.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dm-region-hash.h`
Purpose: dirty-region hash API used by DM mirroring/recovery code. It manages region states, queued bios, pending counts, and recovery flow around a `dm_dirty_log`.

Important symbols: `enum dm_rh_region_states`, `dm_region_hash_create()/destroy()`, mapping helpers between bios/regions/sectors, state getters/setters, `dm_rh_flush()`, pending count helpers, delay/NOSYNC marking, and the recovery start/end control functions. Dependencies are `dm-dirty-log.h`, `struct bio`, and `struct bio_list`.

Integration role: this sits between mirrored I/O submission and the dirty-log backend, deciding which regions are clean, dirty, recovering, or out of sync. Risks: many interfaces have side effects on both in-memory state and the dirty log, and recovery is split into preparation/quiesce/start/end phases that callers must sequence correctly.

Study notes: the API shape suggests concurrency-heavy behavior, but locking details are not visible here.
