# Research: sources/bpf-next/tools/include/linux/unaligned/packed_struct.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/linux/unaligned/packed_struct.h`
Purpose: packed-struct backend for unaligned native-endian accesses.

Important symbols/configuration: packed wrappers `__una_u16/u32/u64` and `__get/__put_unaligned_cpu*`.

Dependencies/integration: depends on `linux/kernel.h` for `__packed` and integer types; likely selected indirectly by vdso/unaligned infrastructure.

Risks/study notes: relies on compiler support for packed accesses; performance/UB characteristics are target-dependent.
