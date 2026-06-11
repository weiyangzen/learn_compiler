# Research: sources/bpf-next/arch/csky/kernel/ptrace.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/ptrace.c`
Implements user regsets, single-step enable/disable, ptrace plumbing, syscall trace entry/exit, register-name lookup, stack entry extraction, and verbose register/TLB dump support. Key integration points are `task_user_regset_view`, `regs_query_register_offset`, `syscall_trace_enter/exit`, and optional CK860 TLB diagnostics. Risks include complex FPU packing/unpacking for `CONFIG_CPU_HAS_FPUV2 && !CONFIG_CPU_HAS_VDSP` and preserving special status bits when writing pt_regs.
