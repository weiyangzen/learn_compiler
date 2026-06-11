# Research: sources/bpf-next/block/blk-mq-sysfs.c

Source group: `group-000963-b9f1617fb4a2`
Grouped report: `Docs/researches/groups/group-000963-b9f1617fb4a2_research.md`

## `sources/bpf-next/block/blk-mq-sysfs.c`
- Purpose: sysfs object model for blk-mq queues, hardware contexts, and CPU contexts.
- Important symbols: kobject release hooks, `blk_mq_hw_ctx_sysfs_entry`, `default_hw_ctx_attrs` (`nr_tags`, `nr_reserved_tags`, `cpu_list`), `blk_mq_sysfs_init()/deinit()`, `blk_mq_sysfs_register()/unregister()`.
- Object hierarchy: queue owns `mq_kobj`; each hctx gets a numbered directory under `mq`; each mapped software context becomes `cpuN` under its hctx. Release hooks free per-cpu ctx storage, hctx cpumask/context arrays, and `ctx_map`.
- Access control: hctx attribute reads take `q->elevator_lock`. Registration/unregistration of hctxs is serialized under `tag_list_lock`.
- Integration role: user-visible sysfs exposure of blk-mq topology and tag counts, tied to disk registration state.
- Risks: registration failure must unwind partially-added kobjects correctly; `blk_mq_sysfs_unregister_hctxs()` is conditional on queue registration state, so callers must respect lifecycle ordering.
- Study notes: this file is mostly kobject plumbing; the only surfaced data here is queue topology/capacity, not live I/O state.
