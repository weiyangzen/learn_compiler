# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_enumval.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_enumval.c`
CO-RE enum-value relocation test for ordinary enums and typedef’d anonymous enums. Like the 64-bit variant, it captures existence and value relocation results and falls back via `data.skip` if the compiler lacks `__builtin_preserve_enum_value`.
