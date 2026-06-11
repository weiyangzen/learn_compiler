# Research: sources/binutils-gdb/gdb/dwarf2/cooked-index-worker.c

Source group: `group-000296-24ba53704bf4`
Grouped report: `Docs/researches/groups/group-000296-24ba53704bf4_research.md`

## `sources/binutils-gdb/gdb/dwarf2/cooked-index-worker.c`
Purpose: shared worker-thread machinery for building cooked-index shards and coordinating state transitions, complaint capture, inclusion inversion, and cache-write sequencing. Important symbols: `cooked_index_worker_result` methods (`get_reader`, `preserve`, `emit_complaints_and_exceptions`, `invert_cu_inclusions`) and `cooked_index_worker` methods (`start`, `wait`, `set`, `write_to_cache`, `done_reading`). Dependencies: thread pool, condition variables, exception objects, deferred warnings, index-cache store context, and main-thread-only reporting rules. Integration role: this is the concurrency/control layer underneath cooked-index creation. Risks/study notes: worker exceptions are stored and reported later on the main thread; state machine transitions (`INITIAL` -> `MAIN_AVAILABLE` -> `FINALIZED` -> `CACHE_DONE`) are monotonic and synchronized; non-main-thread waits are only allowed once the desired state is already reached.
