# Research: sources/bpf-next/arch/parisc/kernel/audit.c

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/kernel/audit.c`
Purpose: registers PA-RISC syscall audit classes and syscall classification.

Important symbols/configuration:
- Builds native class arrays from generic audit include fragments.
- `audit_classify_arch()` treats 32-bit compat arch as alternate class set when enabled.
- `audit_classify_syscall()` special-cases `open`, `openat`, `execve`, `openat2`, otherwise returns compat/native default.
- `audit_classes_init()` registers both compat and native class arrays via `__initcall`.

Dependencies/integration:
- Depends on generic audit subsystem and syscall numbers.

Risks/study notes:
- Uses compile-time generated class tables; syscall-number drift would affect classification.
- Compat/native distinction is narrow: only `AUDIT_ARCH_PARISC` maps to compat path.
