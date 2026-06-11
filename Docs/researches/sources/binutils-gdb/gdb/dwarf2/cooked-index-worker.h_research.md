# Research: sources/binutils-gdb/gdb/dwarf2/cooked-index-worker.h

Source group: `group-000296-24ba53704bf4`
Grouped report: `Docs/researches/groups/group-000296-24ba53704bf4_research.md`

## `sources/binutils-gdb/gdb/dwarf2/cooked-index-worker.h`
Purpose: declarations for per-task worker results and the abstract cooked-index worker state machine. Important symbols: `cooked_index_worker_result`, its abbrev/readers/addrmap/parent-map storage, `catch_error`, inclusion recording, `cooked_state`, and abstract `cooked_index_worker`. Dependencies: abbrev cache, cutu readers, parent maps, addrmaps, deferred warnings, thread primitives, and index-cache support. Integration role: defines the temporary data structures used while scanning DWARF in parallel, before shards are finalized into the permanent cooked index. Risks/study notes: `done_reading` clears reader caches after preserving needed outputs, and `release_shard` transfers addrmap ownership into the shard; subclasses must implement `do_reading` in a thread-safe manner.
