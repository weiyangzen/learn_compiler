# Research: sources/bpf-next/tools/include/nolibc/arch-powerpc.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/arch-powerpc.h`
Purpose: PowerPC syscall glue and runtime setup, including ppc64 TOC handling.

Important symbols/configuration: `sc`-based `__nolibc_syscall0..6`, overflow-bit error negation pattern, `_start()` variants for 32/64-bit, compiler workaround redefining `__no_stack_protector` on 32-bit GCC.

Dependencies/integration: selected through `arch.h`.

Risks/study notes: error handling is done inside the asm sequence by negating return on summary overflow. The TOC/GOT setup for ELFv2 ppc64 is the main ABI-sensitive part.
