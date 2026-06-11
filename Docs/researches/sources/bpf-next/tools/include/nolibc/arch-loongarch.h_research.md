# Research: sources/bpf-next/tools/include/nolibc/arch-loongarch.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/arch-loongarch.h`
Purpose: LoongArch syscall ABI glue and runtime entrypoint.

Important symbols/configuration: `_NOLIBC_SYSCALL_CLOBBERLIST`, `__nolibc_syscall0..6` using `a7/a0..a5`, `_start()`.

Dependencies/integration: included by `arch.h`.

Risks/study notes: explicit temp-register clobber list matters for correctness with inline asm; all syscall wrappers use `"+r"(_arg1)` style return capture.
