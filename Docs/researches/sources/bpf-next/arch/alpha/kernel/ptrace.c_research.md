# Research: sources/bpf-next/arch/alpha/kernel/ptrace.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/ptrace.c`
Purpose: Alpha ptrace backend including register access, software single-step via breakpoints, regset support, and syscall-trace hooks.
Important symbols: `get_reg_addr`, `get_reg`, `put_reg`, `ptrace_set_bpt`, `ptrace_cancel_bpt`, `arch_ptrace`, `syscall_trace_enter`, `syscall_trace_leave`; `BREAKINST` is `call_pal bpt`.
Dependencies/integration: knows Alpha kernel stack layout (`pt_regs` + `switch_stack`), uses `access_process_vm`/`ptrace_access_vm`, and integrates with audit/seccomp/syscall helpers.
Risks/study notes: register numbering is Alpha-specific, with special cases for SP, FPCR, and UNIQUE; single-step is implemented by patching next PC targets, including branches/jumps, so restoring state correctly is critical.
