# Research: sources/bpf-next/arch/s390/include/asm/syscall.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/syscall.h`
Architecture syscall introspection/mutation helpers for tracing and a family of inline `syscall0`..`syscall6` wrappers issuing `svc 0`. It depends on `pt_regs` layout (`int_code`, `gprs`, `orig_gpr2`) and audit arch constants; key integration points are ptrace/seccomp/audit hooks and the explicit use of `PIF_SYSCALL_RET_SET` when forcing return values.
