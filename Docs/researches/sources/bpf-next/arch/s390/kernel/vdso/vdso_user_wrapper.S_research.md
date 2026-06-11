# Research: sources/bpf-next/arch/s390/kernel/vdso/vdso_user_wrapper.S

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/vdso/vdso_user_wrapper.S`
- Userspace-facing vDSO wrappers that provide ABI-compatible entry stubs.
- `vdso_func` macro creates wrappers for `gettimeofday`, `clock_getres`, `clock_gettime`, and `getcpu` that allocate a VDSO stack frame, save `%r14`, zero the backchain, call `__s390_vdso_*`, then restore and return.
- Separate `vdso_syscall` stubs expose `restart_syscall`, `sigreturn`, and `rt_sigreturn` by issuing `svc` directly.
- Motivation is explicit: older glibc versions called vDSO functions without allocating a stack frame, so the wrapper normalizes the frame layout.
- Risks/study notes: stack layout here must stay in sync with user stack unwinding logic in `stacktrace.c`.
