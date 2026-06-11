# Research: sources/binutils-gdb/gprofng/libcollector/synctrace.c

Source group: `group-000462-59448436e022`
Grouped report: `Docs/researches/groups/group-000462-59448436e022_research.md`

## `sources/binutils-gdb/gprofng/libcollector/synctrace.c`
- Purpose: synchronization-delay tracing module for native pthread/sem waits and optional Java sync events, with per-event thresholding to avoid recording short waits.
- Important symbols: `Sync_packet`, `sync_mode`, `sync_scope`, `sync_native`, `sync_java`, `sync_hndl`, `sync_key`, `sync_threshold`; versioned `__real_*` pointers for `pthread_mutex_lock`, `pthread_cond_wait`, `pthread_cond_timedwait`, `pthread_join`, `sem_wait`, and Java hook `__collector_jprofile_enable_synctrace`.
- Dependencies/configuration: parses an `s:` parameter from collector params, with optional `,scope`; negative threshold triggers `sync_calibrate()`; logs packet schema via `collector_interface`; resolves many GLIBC symbol versions with `dlvsym`.
- Integration role: module initialization chains through `__collector_module_init`; interposed wait functions timestamp before/after the real blocking call, collect frame info, and emit `SYNC_PCKT` records when latency exceeds `sync_threshold`. Java code can call `__collector_jsync_begin/end`.
- Risks: initialization recursion is treated as fatal (`abort()` after repeated entry); parameter scanning is ad hoc and character-based; if Java profiling support symbol is absent, requested Java sync tracing is silently disabled except for optional diagnostics; threshold calibration depends on local uncontended mutex timing and may not reflect real workloads.
- Study notes: `scope` values map to native-only, Java-only, or both; reentrance macros differ for native vs Java paths so Java hooks can piggyback on the same module/TSD state.
