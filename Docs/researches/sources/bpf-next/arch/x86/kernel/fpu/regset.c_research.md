# Research: sources/bpf-next/arch/x86/kernel/fpu/regset.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/fpu/regset.c`
Implements ptrace/core-dump regset accessors for FPU, XSAVE, shadow stack SSP, and IA32 compatibility conversions. Important functions are `sync_fpstate()`, `fpu_force_restore()`, `xfpregs_get/set()`, `xstateregs_get/set()`, `ssp_get/set()`, IA32 tag-word conversion helpers, and `fpregs_get/set()`. Dependencies include membuf/regset APIs, usercopy, `mxcsr_feature_mask`, xstate copy helpers, and optional user shadow stack/CET support. Integration role is user-visible register ABI marshalling; risks are malformed user XSAVE buffers, partial-write rejection semantics, IA32 FXSR conversion quirks, and the need to invalidate a stopped task’s cached hardware ownership before modifying fpstate. Study note: `sync_fpstate()` is only needed for current, because non-current stopped tasks have already had their registers saved on switch-out.
