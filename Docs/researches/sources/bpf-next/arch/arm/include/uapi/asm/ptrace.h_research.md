# Research: sources/bpf-next/arch/arm/include/uapi/asm/ptrace.h

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/uapi/asm/ptrace.h`
Purpose: ARM ptrace and user-register ABI definition. Important symbols/config: ARM-specific `PTRACE_*` opcodes, CPSR/processor-mode bit definitions, `struct pt_regs` layout for non-kernel users, register aliases like `ARM_pc`, and `ARM_VFPREGS_SIZE`. Dependencies/integration: central ABI contract for debuggers, signal/core-dump code, syscall entry/exit assembly, and `asm-offsets.c`. Risks/study: this header is heavily coupled to assembly offsets and user-visible debugging ABI; field/order changes are highly constrained.
