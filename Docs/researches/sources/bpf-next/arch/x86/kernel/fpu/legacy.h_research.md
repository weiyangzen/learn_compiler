# Research: sources/bpf-next/arch/x86/kernel/fpu/legacy.h

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/fpu/legacy.h`
Defines low-level legacy/FXSR FPU instruction wrappers and fault-tolerant access macros. Key content includes `user_insn`, `kernel_insn_err`, `kernel_insn`, `ldmxcsr()`, and wrappers such as `fxsave_to_user_sigframe()`, `fxrstor_safe()`, `frstor_from_user_sigframe()`, `fxsave()`. Dependencies are exception-table annotations, STAC/CLAC, user/kernel addressability, and architecture-width differences (`fxsave` vs `fxsaveq`). Integration role is the instruction-level backend used by signal, regset, and core FPU code; risks are subtle fault-model differences between user and kernel accesses and needing correct extable types for restore failures. Study note: these wrappers are the architectural fault boundary for many higher-level FPU flows.
