# Research: sources/bpf-next/kernel/bpf/range_tree.h

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/range_tree.h`
- Public internal header for the range tree allocator structure.
- Important symbols: `struct range_tree` with interval-tree root plus size-ordered root, and the init/destroy/set/clear/query APIs.
- Study note: the API is intentionally small; callers must supply synchronization.
