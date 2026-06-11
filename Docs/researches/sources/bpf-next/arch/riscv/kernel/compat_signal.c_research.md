# Research: sources/bpf-next/arch/riscv/kernel/compat_signal.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/compat_signal.c`
- Purpose: 32-bit compat signal frame construction/restoration for RISC-V kernels handling compat tasks.
- Important symbols: `compat_sigcontext`, `compat_ucontext`, `compat_rt_sigframe`, `COMPAT_SYSCALL_DEFINE0(rt_sigreturn)`, `compat_setup_rt_frame()`, FP save/restore helpers.
- Dependencies: compat ABI structs, VDSO `rt_sigreturn`, altstack helpers, FPU state helpers, user copy/access APIs.
- Integration role: bridges generic signal delivery/return with the compat user ABI, including register marshalling and optional FP context save/restore.
- Risks: ABI layout is long-lived and extensibility-sensitive; comments explain padding placement. FP restore rejects nonzero reserved extension-state words, so future ABI extensions need coordinated updates.
- Study notes: handler always receives `siginfo` and `ucontext` regardless of `SA_SIGINFO`; `regs->ra` is pointed at compat VDSO `rt_sigreturn`.
