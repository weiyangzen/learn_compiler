# Research: sources/bpf-next/arch/x86/kernel/fpu/core.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/fpu/core.c`
This is the main x86 FPU runtime engine: register save/restore, kernel FPU usage, task cloning/reset, signal/KVM support hooks, PKRU/XFD coordination, and exception-code decoding. Important areas include ownership globals (`kernel_fpu_allowed`, `fpu_fpregs_owner_ctx`), `save_fpregs_to_fpstate()`, `restore_fpregs_from_fpstate()`, `kernel_fpu_begin_mask()/kernel_fpu_end()`, `fpu_clone()`, `fpu__clear_user_states()`, guest/KVM helpers, and `fpu__exception_code()`. Dependencies are extensive: XSAVE/FXSAVE/FSAVE backends, task flags, per-task `struct fpu`, XFD/MSR handling, tracepoints, PKRU/CET/AMX feature management, and KVM-only guest ABI routines. Integration role is the correctness-critical state machine between user tasks, kernel users, interrupts, and optional guest contexts; major risks are ownership/invalidation bugs, dynamic xstate/XFD ordering, mixed supervisor/user xstate handling, and architecture-specific exceptions around confidential guests. Study note: separate “memory image validity” from “hardware register ownership” whenever reading this file.
