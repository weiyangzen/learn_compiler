# Research: sources/bpf-next/arch/x86/ia32/audit.c

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/ia32/audit.c`
- Purpose: provides syscall classification tables and a classifier for 32-bit compatibility syscalls used by auditing.
- Important symbols/config: syscall-class arrays ending with `~0U`, and `ia32_classify_syscall()` mapping a handful of syscalls to `AUDITSC_*` classes, defaulting to `AUDITSC_COMPAT`.
- Dependencies/integration: consumes generated `__NR_*` numbers from `asm/unistd_32.h` and generic audit class include fragments.
- Risks/study notes: classification is intentionally sparse; most syscalls use the generic compat class.
