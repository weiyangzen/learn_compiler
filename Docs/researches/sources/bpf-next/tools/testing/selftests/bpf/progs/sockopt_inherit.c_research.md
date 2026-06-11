# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sockopt_inherit.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sockopt_inherit.c`
Purpose: custom sockopt inheritance test using cloned and non-cloned socket storage. Three storage maps distinguish cloned listener->child inheritance (`cloned1_map`, `cloned2_map`) from listener-only state; `get_storage()`, `_getsockopt()`, and `_setsockopt()` read/write one-byte values keyed by custom optnames. Study note: the `page_size` trimming logic also exercises large-user-buffer handling.
