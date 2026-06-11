# Research: sources/bpf-next/arch/x86/include/uapi/asm/ptrace-abi.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/ptrace-abi.h`
Purpose: x86 ptrace register offsets and request numbers. Important symbols: i386 register indices, x86-64 frame offsets, `PTRACE_GETREGS`, `PTRACE_ARCH_PRCTL`, `PTRACE_SYSEMU*`, `PTRACE_SINGLEBLOCK`. Dependencies/integration: debugger ABI and low-level register access conventions. Risks/study notes: 64-bit offsets only apply in assembler/frame-offset contexts; comments distinguish callee-preserved vs always-saved registers.
