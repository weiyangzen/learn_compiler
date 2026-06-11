# Research: sources/bpf-next/tools/include/nolibc/arch-mips.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/arch-mips.h`
Purpose: MIPS O32/N32/64 syscall glue with ABI-specific stack/register handling and runtime entrypoint.

Important symbols/configuration: ABI checks, delayed-slot-aware inline asm, stack reserve macros for O32, `__nolibc_syscall0..6`, `__start()` startup.

Dependencies/integration: selected by `arch.h`; higher-level wrappers rely on its negative errno return convention.

Risks/study notes: this is one of the trickiest arch backends: delayed slots, split O32 vs N32/64 argument passing, `_ABIO32` extra stack slots, and special `_ABI64` `t9` setup.
