# Research: sources/bpf-next/tools/testing/selftests/powerpc/copyloops/mem_64.S

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/mem_64.S`
Purpose: userspace copy of PowerPC `memset`/`memmove`-related assembly routines, including backward-copy logic. Important symbols are `memset`, `__memset16/32/64`, `memmove`, and `backwards_memcpy`, with stack macros from the local asm headers. Integration is through `memmove_validate.c` and stubbed symbol names; study notes are overlap handling and ABI-preserving stack/register usage rather than exception recovery.
