# Research: sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace32.c

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace32.c`
Purpose: compat ptrace implementation for 32-bit tracers/processes on 64-bit kernels, including mixed-width peek/poke operations.

Important symbols/configuration: `compat_arch_ptrace()` handles 32-bit access to process memory, 32-bit views of GPR/FPR state, and special `*_3264` requests that let a 32-bit debugger inspect 64-bit tasks; `FPRNUMBER/FPRHALF/FPRINDEX` compute 32-bit-word addressing into 64-bit FPR storage.

Dependencies/integration: delegates many operations to `arch_ptrace()` and shared helpers like `ptrace_get_reg()`/`ptrace_put_reg()` and `task_user_regset_view(current)`.

Risks: width-splitting logic is delicate, especially odd/even 32-bit halves of 64-bit registers; some semantics depend on the current task’s view selection, not only the child’s architecture.

Study notes: this file is mainly ABI shimming; compare its `PTRACE_PEEKUSR[_3264]` behavior with native `arch_ptrace()`.
