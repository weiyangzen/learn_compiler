# Research: sources/bpf-next/arch/sparc/kernel/audit.c

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/kernel/audit.c`
Purpose: native SPARC audit syscall classification and audit-class registration. Important symbols: native `dir_class`/`read_class`/`write_class`/`chattr_class`/`signal_class`, `audit_classify_arch()`, `audit_classify_syscall()`, and `audit_classes_init()`. Integration/risk/study: this wires SPARC syscall numbers into the generic audit framework and conditionally registers 32-bit compat classes when `CONFIG_COMPAT` is enabled.
