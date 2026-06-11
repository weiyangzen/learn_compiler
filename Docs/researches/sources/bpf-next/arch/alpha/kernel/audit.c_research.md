# Research: sources/bpf-next/arch/alpha/kernel/audit.c

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/kernel/audit.c`
- Purpose: provides Alpha syscall audit classification tables and registers generic audit classes at init.
- Dependencies/integration/risk/study notes: depends on generic syscall class lists and Alpha `__NR_*` values; `audit_classify_syscall()` special-cases only open/openat/execve/openat2. `audit_classify_arch()` always returning `0` is notable: architecture tagging is effectively absent here, so this is a thin integration layer.
