# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_ptr_as_arr.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_ptr_as_arr.c`
This validates that a pointer to struct can be treated with array-style indexing in a CO-RE read (`in[2].a`). The file is intentionally minimal: shared `data`, a one-field struct, and one `CORE_READ()` call. Its role is to exercise accessor encoding for pointer-as-array syntax; the main study note is that correctness is about relocation/accessor semantics, not real bounds safety.
