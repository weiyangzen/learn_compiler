# Research: sources/bpf-next/arch/arm64/include/uapi/asm/ucontext.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/ucontext.h`
Purpose: arm64 `ucontext` UAPI layout.

Important symbols/configuration: `struct ucontext` with `uc_flags`, `uc_link`, `uc_stack`, `uc_sigmask`, fixed extra unused space for glibc’s 1024-bit `sigset_t`, and trailing `sigcontext`.

Dependencies/integration: used by signal handlers, libc, and unwind/runtime machinery.

Risks/study notes: the explicit padding for glibc’s larger signal mask is ABI glue that must not be “cleaned up.”
