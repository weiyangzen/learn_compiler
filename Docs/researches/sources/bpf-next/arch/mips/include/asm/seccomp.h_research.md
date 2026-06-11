# Research: sources/bpf-next/arch/mips/include/asm/seccomp.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/seccomp.h`
- Purpose: MIPS seccomp compatibility-mode syscall whitelist helper before including generic seccomp support.
- Key symbols: `get_compat_mode1_syscalls()` returning O32 or N32 syscall lists terminated by `-1`.
- Dependencies/integration/risk: depends on `CONFIG_COMPAT`, ABI-specific syscall bases, and thread flags like `TIF_32BIT_REGS`. Risk is ABI dispatch correctness; a bad mode choice breaks seccomp emulation/translation behavior.
