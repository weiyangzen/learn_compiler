# Research: sources/bpf-next/include/linux/compaction.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/compaction.h`
Purpose: public MM compaction interface and result taxonomy, with config-gated stubs when compaction is disabled.

- Important symbols: `enum compact_priority`, `enum compact_result`, `compact_gap(order)`, `current_is_kcompactd()`, and exported compaction control APIs such as `try_to_compact_pages()`, `compaction_suitable()`, `wakeup_kcompactd()`.
- Configuration: `CONFIG_COMPACTION` switches between real declarations and no-op/false inline fallbacks. `CONFIG_SYSFS && CONFIG_NUMA` additionally gates node registration helpers.
- Dependencies: refers to MM types such as `struct zone`, `pg_data_t`, `struct page`, `gfp_t`, `struct alloc_context`, and task flags like `PF_KCOMPACTD`.
- Integration role: shared contract between page allocator/reclaim code and compaction implementation; headers using it can compile even without compaction support.
- Risks: `enum compact_result` is tracepoint-coupled; comment explicitly warns additions must be mirrored in trace headers. Stubbed false/no-op behavior can materially change call-site logic across configs.
- Study notes: `compact_gap()` encodes policy, not just math; it deliberately overprovisions migration targets to improve success odds.
