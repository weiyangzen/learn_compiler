# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_module.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_module.c`
Module-BTF CO-RE test for the `bpf_testmod` module, with both probed (`raw_tp`) and direct BTF (`tp_btf`) attachment styles. Key symbols are the locally declared `bpf_testmod_test_read_ctx` with `preserve_access_index`, `core_reloc_module_output`, and helpers like `bpf_core_type_size()`, `bpf_core_type_exists()`, and `bpf_core_field_exists()`. It validates that module types relocate correctly through both access modes; watch the builtin guard and the pid/task sanity checks that keep user-space harness noise out.
