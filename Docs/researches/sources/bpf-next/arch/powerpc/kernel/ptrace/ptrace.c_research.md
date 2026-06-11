# Research: sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace.c

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace.c`
Purpose: top-level PowerPC ptrace syscall backend plus syscall entry/exit tracing hooks.

Important symbols/configuration: `arch_ptrace()` dispatches legacy requests, regset copy requests, debug register operations, and PowerPC-specific hwdebug ioctls; `ptrace_disable()` clears stepping on detach; `do_syscall_trace_enter()` sequences ptrace, seccomp, tracepoints, and audit, with explicit ABI handling for `r3` vs `orig_gpr3`; `do_syscall_trace_leave()` handles exit tracepoints and syscall-exit ptrace notifications; `pt_regs_check()` compile-time validates `pt_regs`, `user_pt_regs`, and UAPI offsets.

Dependencies/integration: sits between generic kernel ptrace/seccomp/audit code and the PowerPC-specific regset/helper files; relies on `user_ppc_native_view` and register constants from UAPI.

Risks: syscall tracing order is ABI-sensitive; comments explicitly document the register contract visible to tracers. `pt_regs_check()` is critical build-time protection against silent ABI drift.

Study notes: this file is the control path; the register marshaling details live mostly in `ptrace-view.c` and feature-specific helpers.
