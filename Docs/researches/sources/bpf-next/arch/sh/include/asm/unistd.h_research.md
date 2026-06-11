# Research: sources/bpf-next/arch/sh/include/asm/unistd.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/unistd.h`
- Purpose/key symbols: SH syscall-number wrapper and feature-selection macros for legacy syscalls, plus `NR_syscalls`.
- Dependencies/integration/risks: Userspace ABI-facing: the `__ARCH_WANT_*` set controls which legacy syscall entry points are built. Also explicitly marks `clone3` as broken.
