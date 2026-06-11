# Research: sources/bpf-next/drivers/md/dm-vdo/thread-registry.c

Source group: `group-002090-a809c4b5107b`
Grouped report: `Docs/researches/groups/group-002090-a809c4b5107b_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/thread-registry.c`
- Purpose: generic current-thread-to-pointer registry with safe concurrent lookup.
- Key symbols/configuration: `vdo_initialize_thread_registry`, `vdo_register_thread`, `vdo_unregister_thread`, `vdo_lookup_thread`; update path uses `spin_lock`, lookup uses RCU list traversal keyed by `current`.
- Dependencies/integration: uses kernel RCU/list primitives and `permassert.h`; reused by `thread-device.c` and likely other per-thread registries.
- Risks/study notes: caller owns `struct registered_thread` storage and must keep it alive through unregister plus the post-`synchronize_rcu()` window. Duplicate registration by the same task is tolerated but asserted as unexpected.
