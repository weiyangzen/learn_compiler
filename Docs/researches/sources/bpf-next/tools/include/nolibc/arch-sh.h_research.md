# Research: sources/bpf-next/tools/include/nolibc/arch-sh.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/arch-sh.h`
Purpose: SuperH syscall backend and entry wrapper.

Important symbols/configuration: `trapa #31` based `__nolibc_syscall0..6`, `_start_wrapper()` that emits a global `_start` label manually to avoid C prologue corrupting `sp`.

Dependencies/integration: selected by `arch.h`.

Risks/study notes: the manually emitted `_start` symbol inside inline asm is unusual and ABI-sensitive; delay-slot handling around `bsr` is explicit.
