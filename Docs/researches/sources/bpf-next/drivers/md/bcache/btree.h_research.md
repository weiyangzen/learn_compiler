# Research: sources/bpf-next/drivers/md/bcache/btree.h

Source group: `group-002074-5ca776459a95`
Grouped report: `Docs/researches/groups/group-002074-5ca776459a95_research.md`

## `sources/bpf-next/drivers/md/bcache/btree.h`
Purpose: public btree contract, core data structures, locking/walk macros, and small inline helpers used across bcache.
Important symbols/configuration: `struct btree_write`, `struct btree`, `enum btree_flags`, `struct btree_op`, `struct btree_check_state`; traversal macros `bcache_btree()` and `bcache_btree_root()` encode lock level policy and retry-on-`-EINTR`.
Dependencies/integration: includes `bset.h` and `debug.h`; exported APIs are consumed by request, journal, GC, moving GC, and debug code.
Risks: heavy macro control flow hides lock/unlock and wait cleanup; `rw_lock()/rw_unlock()` increment `seq` on write lock transitions, so cache-miss placeholder logic depends on callers preserving that protocol.
Study notes: the file-level comments are the best map of intended invariants: log-structured nodes on disk, reserve-backed node allocation, journal pinning of dirty leaves, and lock escalation through `op->lock`.
