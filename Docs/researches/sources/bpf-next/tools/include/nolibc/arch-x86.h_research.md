# Research: sources/bpf-next/tools/include/nolibc/arch-x86.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/arch-x86.h`
Purpose: combined i386 and x86_64 syscall backends, startup code, and optimized x86_64 memory primitives.

Important symbols/configuration: `__nolibc_syscall0..6` for both ABIs, `__ARCH_WANT_SYS_OLD_SELECT` on i386, `_start()` implementations, x86_64-provided `memmove/memcpy/memset` asm with `NOLIBC_ARCH_HAS_*`.

Dependencies/integration: main low-level backend for x86 builds; higher string code conditionally skips generic implementations when `NOLIBC_ARCH_HAS_*` is defined.

Risks/study notes: i386 six-arg syscall path is special because `ebp` must be staged via stack. x86_64 inline asm memory routines are performance-critical and effectively part of ABI-visible runtime behavior.
