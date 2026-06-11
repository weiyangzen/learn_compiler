# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_existence.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_existence.c`
CO-RE relocation selftest that uses a shared `data.in/data.out` blob and a `raw_tracepoint/sys_enter` program to record whether specific fields exist and, if they do, read them. Key symbols are `core_reloc_existence`, `core_reloc_existence_output`, `bpf_core_field_exists()`, and `BPF_CORE_READ()`, with sentinel fallback values showing the “field missing” path. It integrates into the CO-RE matrix by checking plain, anonymous, array, and nested-struct fields; study the dual expression forms (`in->a` vs `struct ..., a`) and note the risk that this only validates relocation metadata, not semantic correctness beyond the chosen fields.
