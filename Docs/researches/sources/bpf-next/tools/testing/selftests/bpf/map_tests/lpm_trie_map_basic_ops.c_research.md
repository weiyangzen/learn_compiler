# Research: sources/bpf-next/tools/testing/selftests/bpf/map_tests/lpm_trie_map_basic_ops.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/map_tests/lpm_trie_map_basic_ops.c`
Large userspace test suite for LPM trie semantics, with a software reference implementation (`tlpm_*`) used to cross-check kernel behavior. Key coverage includes prefix matching, deletion, `get_next_key()`, concurrent update/delete/lookup/get-next-key races, update-flag semantics, full-map behavior, and ordered iteration for string and integer keys. It depends on `BPF_F_NO_PREALLOC`, BPF trie key layouts, pthreads, and endian helpers. Main study note is that this file is both spec and stress test: the `tlpm_*` list model documents expected longest-prefix semantics more clearly than kernel-facing calls alone.
