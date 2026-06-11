# Research: sources/bpf-next/arch/x86/include/asm/audit.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/audit.h`
- Purpose: declares IA32 syscall classification tables/functions for audit subsystem use.
- Important symbols: `ia32_classify_syscall()`, class arrays `ia32_dir_class`, `ia32_write_class`, `ia32_read_class`, `ia32_chattr_class`, `ia32_signal_class`.
- Dependencies/integration: ties x86 compat syscall numbering into generic Linux audit policy evaluation.
- Risks/study notes: header is declaration-only; meaning of classes lives elsewhere.
