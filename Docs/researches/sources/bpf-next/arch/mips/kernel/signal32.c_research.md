# Research: sources/bpf-next/arch/mips/kernel/signal32.c

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/signal32.c`
- Purpose: compat wrappers for 32-bit signal syscalls on kernels where the main native path is not plain o32.
- Important symbols: `sys32_sigsuspend()` forwarding to `compat_sys_rt_sigsuspend`, and `SYSCALL_DEFINE3(32_sigaction, ...)` translating `compat_sigaction` to/from `k_sigaction`.
- Dependencies/integration: uses `compat_sigset_t`, `compat_sigaction`, `do_sigaction()`, and compat user-access helpers; shares signal semantics with the common/native signal code rather than implementing frame setup itself.
- Risks: handler pointer conversion goes through signed 32-bit `s32 handler` then to `void __user *`; correctness depends on ABI expectations for sign extension and userspace layout.
- Study notes: this file is narrow in scope; it only adapts old-style syscall arguments and masks, not delivery/return mechanics.
