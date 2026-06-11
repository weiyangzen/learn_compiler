# Research: sources/bpf-next/tools/include/nolibc/arch-sparc.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/arch-sparc.h`
Purpose: SPARC 32/64 syscall backend, startup stub, and arch-specific fork/vfork normalization.

Important symbols/configuration: `_NOLIBC_SYSCALL` trap sequence differs for v8/v9, `__nolibc_syscall0..6`, `_start()`, `_sys_fork`, `_sys_vfork`.

Dependencies/integration: includes `<linux/unistd.h>` for syscall numbers; selected via `arch.h`.

Risks/study notes: SPARC child return value normalization is notable: kernel returns parent pid in child, so wrappers translate that to `0`.
