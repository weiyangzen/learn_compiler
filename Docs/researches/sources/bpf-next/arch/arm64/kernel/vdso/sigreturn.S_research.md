# Research: sources/bpf-next/arch/arm64/kernel/vdso/sigreturn.S

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vdso/sigreturn.S`
Purpose: exports the vDSO signal-restorer trampoline `__kernel_rt_sigreturn`. The file is deliberately comment-heavy because unwinders depend on the exact code sequence: it starts with a compatibility NOP, avoids `SYM_FUNC_START()` so no BTI landing pad is emitted, and performs `mov x8, #__NR_rt_sigreturn; svc #0`. Dependencies are the syscall ABI and the linker script export list. Major risk is ABI fragility: both the unwind behavior and signal-return detection rely on the exact instruction sequence and symbol placement.
