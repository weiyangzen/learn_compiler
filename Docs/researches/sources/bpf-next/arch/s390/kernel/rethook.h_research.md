# Research: sources/bpf-next/arch/s390/kernel/rethook.h

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/rethook.h`
Purpose: minimal local header for the s390 rethook trampoline callback declaration.

- Exposes only `unsigned long arch_rethook_trampoline_callback(struct pt_regs *regs);`.
- Integration role: shares the C callback prototype with assembly or nearby arch-specific rethook code without pulling larger headers.
- Risk/study note: intentionally tiny; any mismatch with the trampoline assembly signature would be caught only at integration/link/runtime.
