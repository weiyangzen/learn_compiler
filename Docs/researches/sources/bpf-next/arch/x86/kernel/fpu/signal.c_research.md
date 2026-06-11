# Research: sources/bpf-next/arch/x86/kernel/fpu/signal.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/fpu/signal.c`
Handles saving/restoring FPU and xstate in signal frames, including legacy IA32 quirks and magic markers for extended state. Key routines are `check_xstate_in_sigframe()`, `copy_fpstate_to_sigframe()`, `restore_fpregs_from_user()`, `__fpu_restore_sig()`, `fpu__restore_sig()`, `fpu__alloc_mathframe()`, and `fpu__get_fpstate_size()`. Dependencies include signal-frame layouts, xsave/fxsave/frstor backends, user-access fault handling, `FP_XSTATE_MAGIC1/2`, per-task fpstate sizes/features, and tracepoints. Integration role is the user ABI boundary for signal delivery and `sigreturn`; risks are high because malformed user frames can trigger restore faults, IA32 “histerical raisins” compatibility rules require mixed legacy/FX handling, and supervisor-state preservation must be maintained when restoring only user state. Study note: the code distinguishes `buf` from `buf_fx` because 32-bit FXSR frames prepend a legacy `fregs_state` header before the aligned extended area.
