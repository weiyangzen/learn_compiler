# Research: sources/bpf-next/arch/sparc/kernel/compat_audit.c

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/kernel/compat_audit.c`
Purpose: 32-bit compat audit syscall classification tables for SPARC64 compat mode. Important symbols: `sparc32_*_class[]` arrays and `sparc32_classify_syscall()`, built with `__32bit_syscall_numbers__`. Integration/risk/study: this is the compat sidecar consumed by `audit.c` and mirrors native classification policy against 32-bit syscall numbering.
