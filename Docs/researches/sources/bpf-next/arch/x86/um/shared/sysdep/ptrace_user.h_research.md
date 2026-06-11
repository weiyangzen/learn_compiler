# Research: sources/bpf-next/arch/x86/um/shared/sysdep/ptrace_user.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/shared/sysdep/ptrace_user.h`
Purpose: user-space-side register index helpers and ptrace constant compatibility. Important symbols: `PT_OFFSET`, `PT_SYSCALL_NR_OFFSET`, `REGS_IP_INDEX`, `PTRACE_SYSEMU_SINGLESTEP` fallback. Integration role: supports host-side ptrace control code and stub tooling. Risks/study notes: generated offsets must match actual host `struct user_regs_struct`.
