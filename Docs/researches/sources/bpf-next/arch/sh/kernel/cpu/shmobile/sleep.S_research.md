# Research: sources/bpf-next/arch/sh/kernel/cpu/shmobile/sleep.S

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/shmobile/sleep.S`
- Purpose: self-contained suspend/resume assembly copied into on-chip RAM; `sh_mobile_sleep_enter_start..end` saves CPU/MMU/cache/register state, optionally invokes self-refresh hooks, programs standby mode, then executes `sleep`; `sh_mobile_sleep_resume_start..end` restores state and returns with `rte`.
- Integration: layout depends on `struct sh_sleep_data` offsets/macros from `asm/suspend.h`, and on `pm.c` placing entry code, board hooks, and resume code at precise offsets. Risk/study: this is ABI-like firmware code inside the kernel; any offset/register mismatch breaks suspend resume catastrophically.
