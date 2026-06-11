# Research: sources/bpf-next/arch/powerpc/include/asm/syscall.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/syscall.h`
- Arch implementation of the generic syscall inspection/mutation API using `pt_regs`.
- It defines `syscall_fn` type shape depending on syscall wrappers, exports syscall tables, and implements helpers for syscall number, rollback, error/return extraction, argument get/set, and audit architecture identification.
- Integration role is ptrace/seccomp/audit/tracing infrastructure and generic kernel syscall manipulation code.
- Risks/study notes: SCV vs traditional syscall paths have different error conventions, with SCV using error-encoded return values and classic syscalls using CCR bit `0x10000000`; compat masking in `syscall_get_arguments()` is a key 32-bit-on-64-bit detail.
