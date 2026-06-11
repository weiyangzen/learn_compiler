# Research: sources/bpf-next/arch/alpha/include/uapi/asm/signal.h

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/signal.h`
- Purpose: defines Alpha signal numbers, `SA_*` flags, stack sizes, mask operations, and userspace-visible `sigaction`, `sigaltstack`, and legacy `sigstack`.
- Dependencies/integration/risk/study notes: intentionally diverges from i386 numbering for OSF/1 compatibility; includes `asm-generic/signal-defs.h` for shared pieces. Risk areas are ABI quirks (`NSIG == 32`, `SIGRTMIN == 32`, old libc header poking, `__user` pointers) and the nonportable signal numbering.
