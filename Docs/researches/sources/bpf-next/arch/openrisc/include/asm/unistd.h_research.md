# Research: sources/bpf-next/arch/openrisc/include/asm/unistd.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/unistd.h`
- Purpose: arch syscall feature toggles before importing UAPI numbers.
- Important symbols: `__ARCH_WANT_STAT64`, `__ARCH_WANT_SYS_FORK`, `__ARCH_WANT_SYS_CLONE`, `__ARCH_WANT_TIME32_SYSCALLS`.
- Dependencies/integration: shapes generic syscall table generation.
- Risks/study notes: these opts preserve older ABI expectations, including 32-bit time syscalls.
