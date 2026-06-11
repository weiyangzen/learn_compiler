# Research: sources/bpf-next/arch/x86/include/asm/compat.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/compat.h`
- Purpose: defines x86 compat ABI types, 32-bit stat/statfs layouts, and syscall-mode helpers for IA32/x32.
- Important symbols: compat typedefs, `struct compat_stat`, `struct compat_statfs`, `in_x32_syscall()`, `in_32bit_syscall()`, `in_compat_syscall()`, `compat_need_64bit_alignment_fixup`, optional `copy_siginfo_to_user32()`.
- Dependencies/integration: bridges native kernel code to 32-bit user ABI; depends on `task_pt_regs(current)->orig_ax` and syscall-bit conventions.
- Risks/study notes: x32 detection is encoded in syscall-number high bit, not ELF machine alone; structure layouts are ABI-critical.
