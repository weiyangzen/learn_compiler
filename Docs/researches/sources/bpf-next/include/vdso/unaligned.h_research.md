# Research: sources/bpf-next/include/vdso/unaligned.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/vdso/unaligned.h`
Purpose: UB-safe unaligned load/store helpers implemented via `__builtin_memcpy`. Integration is generic; study the type gymnastics around `__unqual_scalar_typeof`, which avoid aliasing/const pitfalls.
