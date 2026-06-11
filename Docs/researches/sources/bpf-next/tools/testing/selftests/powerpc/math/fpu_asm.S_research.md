# Research: sources/bpf-next/tools/testing/selftests/powerpc/math/fpu_asm.S

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/math/fpu_asm.S`
Purpose: assembly helpers for loading/checking FPU register state, testing preservation across `fork`, and spinning until preemption/signal tests stop. Important symbols are `check_fpu`, `check_all_fprs`, `test_fpu`, and `preempt_fpu`, along with the stack/FPU save macros. Integration is central to the FPU syscall/preempt/signal tests; risks are register-clobber assumptions and tight coupling to `mcontext`/calling-convention expectations.
