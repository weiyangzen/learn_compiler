# Research: sources/bpf-next/arch/arm64/include/asm/ptrace.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/ptrace.h`
Purpose: architectural register-state definitions and ptrace/register helpers. Important pieces are EL init `PSTATE` constants, AArch32 CPSR definitions and compat conversions, `struct pt_regs` layout (including `orig_x0`, `syscallno`, `pmr`, and stackframe metadata), mode/IRQ helpers, register accessors, return-value helpers, and frame/IP/LR utilities. Risk: `pt_regs` is ABI-critical for tracing, signals, unwinding, and syscall entry, and compat sign-extension rules are easy to miss.
