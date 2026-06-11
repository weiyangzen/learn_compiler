# Research: sources/bpf-next/fs/btrfs/transaction.c

Source group: `group-003546-704a522cb676`
Grouped report: `Docs/researches/groups/group-003546-704a522cb676_research.md`

## `sources/bpf-next/fs/btrfs/transaction.c`

- Purpose: core Btrfs transaction engine. It owns transaction creation/joining, metadata reservation, root tracking, delayed-ref/drity-block-group flushing, snapshot creation, qgroup commit interactions, superblock update, commit wait paths, async commit triggering, and abort/cleanup.
- Important symbols/configuration: `btrfs_blocked_trans_types[]` encodes which transaction-entry modes are blocked by each state; `join_transaction()` and `start_transaction()` build or attach handles with reservation logic; `record_root_in_trans()`/`btrfs_record_root_in_trans()` tag shareable roots and initialize reloc roots; `btrfs_commit_transaction()` is the main state machine transitioning through `TRANS_STATE_*`, running delayed items/refs, pending snapshots, root commits, qgroup accounting, tree-log exclusion, writeback, super writes, and final completion; `create_pending_snapshot()` and `qgroup_account_snapshot()` are the snapshot-specific heavy paths.
- Dependencies/integration: tightly coupled to almost every Btrfs subsystem visible here: extent/tree roots, block reservations, delayed refs/items, qgroups, relocation, scrub, ordered extents, device replace/stats, block groups, tree logging, UUID tree, fscrypt, and superblock writeout. The file is effectively the coordination point for metadata consistency.
- Risks/study notes: the code is concurrency-heavy and barrier-heavy (`smp_*`, waitqueues, refcounts, lockdep hooks, multiple mutex/spinlock domains), so correctness depends on subtle ordering guarantees; error handling is “abort first, minimal local cleanup later,” which is efficient but easy to misread; comments document many invariants explicitly and are part of the implementation contract; snapshot/qgroup handling includes partial “mini-commit” logic, which is a good area to study together with root state transitions and `switch_commit_roots()`.
