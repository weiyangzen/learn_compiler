# Research: sources/bpf-next/arch/x86/kernel/fpu/internal.h

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/fpu/internal.h`
Small internal header defining FPU backend feature predicates and internal prototypes. Important helpers are `use_xsave()`, `use_fxsr()`, and `WARN_ON_FPU`, plus declarations for `init_fpstate`, `fpstate_init_user()`, and `fpstate_reset()`. Dependencies are CPU feature checks and optional `CONFIG_X86_DEBUG_FPU`. Integration role is to centralize tiny policy helpers used across the FPU subsystem; risk is low, though these predicates are pervasive and silently shape many branches. Study note: `WARN_ON_FPU` compiles away almost entirely without debug FPU support.
