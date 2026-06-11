# Research: sources/bpf-next/arch/sh/include/asm/seccomp.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/seccomp.h`
- Purpose/key symbols: Seccomp syscall-number aliases and native audit architecture constants for SH, including endianness-sensitive `SECCOMP_ARCH_NATIVE`.
- Dependencies/integration/risks: Integrates seccomp fast-path assumptions with the SH syscall table. Risk is ABI-facing: wrong arch value breaks seccomp filter matching.
