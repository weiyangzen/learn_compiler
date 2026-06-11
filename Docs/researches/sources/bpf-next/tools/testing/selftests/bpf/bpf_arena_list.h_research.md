# Research: sources/bpf-next/tools/testing/selftests/bpf/bpf_arena_list.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_arena_list.h`
- Purpose: intrusive singly linked list primitives aware of the arena address space, plus a safe iteration macro that tolerates deletion.
- Important symbols: `arena_list_node_t`, `arena_list_head_t`, `list_entry[_safe]`, `list_for_each_entry`, `list_add_head()`, `__list_del()`, `list_del()`, and the poison constants.
- Dependencies/integration: depends on `bpf_arena_common.h` for `__arena`, `arena_container_of`, casts, and `WRITE_ONCE`; supplies no-op iterator stubs for non-BPF builds.
- Risks/study notes: this is low-level infrastructure with manual cast switching between “kernel” and “user” address spaces. Correctness depends on the macros being used with properly annotated arena pointers.
