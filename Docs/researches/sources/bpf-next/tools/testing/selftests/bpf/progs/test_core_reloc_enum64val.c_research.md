# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_enum64val.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_enum64val.c`
CO-RE enum-value relocation test for 64-bit enum constants, gated on `__clang_major__ >= 15`. It records existence and relocated values for named signed/unsigned enum64 members using `bpf_core_enum_value_exists()` and `bpf_core_enum_value()`; `data.skip` documents compiler capability fallback.
