# Research: sources/bpf-next/arch/x86/kernel/fpu/bugs.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/fpu/bugs.c`
Performs boot-time FPU bug detection, specifically the classic FDIV test. The key function `fpu__init_check_bugs()` gates on `X86_FEATURE_FPU`, uses `kernel_fpu_begin()/end()`, runs the historic floating-point divide sequence, and sets `X86_BUG_FDIV` plus a warning if the result is wrong. Dependencies are boot CPU capability bits and in-kernel FPU usage helpers. Integration role is early CPU bug marking that later code can consult; risk is low but it assumes alternative-patched FPU entry/exit helpers are ready. Study note: the code intentionally ignores exception-status probing and only detects correctness bugs.
