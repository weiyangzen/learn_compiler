# Research: sources/bpf-next/arch/x86/include/uapi/asm/ptrace.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/ptrace.h`
Purpose: user-visible `struct pt_regs` layouts for x86 plus inclusion of ptrace ABI and flag definitions. Important symbols: `struct pt_regs` for i386 and x86-64. Dependencies/integration: used by userspace debuggers, tracers, and signal/exception tooling. Risks/study notes: excluded from `__KERNEL__`; layout must match low-level entry/save frames exactly.
