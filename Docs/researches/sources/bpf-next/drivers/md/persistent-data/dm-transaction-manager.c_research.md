# Research: sources/bpf-next/drivers/md/persistent-data/dm-transaction-manager.c

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-transaction-manager.c`
- Purpose: transaction scope manager tying together block manager and space map, enforcing copy-on-write immutability, reference counting, commit phases, shadow tracking, and non-blocking read clones.
- Important symbols/configuration: `struct dm_transaction_manager`, shadow table (`shadow_info`, RB buckets), prefetch set for clones, `dm_tm_pre_commit/commit/new_block/shadow_block/read_lock/inc/dec/ref`, `dm_tm_with_runs()`, and `dm_tm_create_with_sm/open_with_sm`.
- Dependencies: depends on block manager, both space-map implementations, hashing helper, and kernel RB tree/mutex/spinlock infrastructure.
- Integration role: this is the coordination layer every higher-level persistent structure uses. It owns allocation, block shadowing, and commit ordering.
- Risks: clone managers are read-mostly and many APIs intentionally return `-EWOULDBLOCK`; consumers must handle that path. Shadow tracking can silently miss inserts on allocation failure, which is acceptable but may cause redundant shadows. `dm_tm_commit()` assumes the caller has already prepared and locked the superblock for phase 2.
- Study notes: `dm_tm_pre_commit()` flushes everything except the caller-managed superblock. `dm_tm_shadow_block()` optimizes repeated mutation of already-shadowed blocks and tells callers whether child refcounts must be incremented because the block was shared.
