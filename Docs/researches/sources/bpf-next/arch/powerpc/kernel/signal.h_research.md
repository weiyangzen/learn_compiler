# Research: sources/bpf-next/arch/powerpc/kernel/signal.h

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/signal.h`
- Purpose: shared declarations and usercopy helper macros for PowerPC signal implementation across 32/64-bit code paths.
- Important symbols: `get_sigframe()`, `handle_signal32()`, `handle_rt_signal32()`, `handle_rt_signal64()`, `signal_fault()`; `__get_user_sigset()` and `unsafe_get_user_sigset()`; a large set of `unsafe_copy_*` macros for FPR/VSX/TM state; fallback inline stubs when features are disabled.
- Dependencies: config gates for VSX, FPU, TM, PPC64; task/thread register layout; unsafe usercopy macro conventions.
- Integration role: provides the low-level per-feature register marshalling primitives used by signal frame construction/restoration code.
- Risks: macro-heavy code is easy to misuse; correctness depends on config combinations and exact register-array layout; one visible macro uses `failed` as the label in `unsafe_copy_ckfpr_from_user()` instead of the macro parameter name, which is a compile/expansion risk if not matched by callers.
- Study notes: this header encodes the feature matrix for signal-state copying more than policy; read it alongside `signal.c` and the 32/64-bit signal-frame builders not shown here.
