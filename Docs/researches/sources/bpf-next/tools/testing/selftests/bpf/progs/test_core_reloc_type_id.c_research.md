# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_type_id.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_type_id.c`
This file exercises `bpf_core_type_id_local()` and `bpf_core_type_id_kernel()` for anonymous and named types, including typedefs and arrays. Important symbols are the preserved globals `t1`–`t6`, which keep BTF for local types alive, and `core_reloc_type_id_output`. It integrates as type-ID relocation coverage; the key study note is the comment about historical Clang bugs and why `__builtin_preserve_type_info` is used as a proxy feature check.
