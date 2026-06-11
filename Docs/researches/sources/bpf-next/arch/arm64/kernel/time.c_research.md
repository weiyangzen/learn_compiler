# Research: sources/bpf-next/arch/arm64/kernel/time.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/time.c`
Purpose: arm64 time initialization and profiling PC extraction. `profile_pc()` walks the current stack until it finds a non-lock-function PC, while `time_init()` performs OF clock init, timer probe, broadcast hrtimer setup, architected timer rate validation, `lpj_fine` calibration, and paravirt time init. Dependencies are `arch_stack_walk()`, `arm_arch_timer`, `of_clk_init()`, `timer_probe()`, and `pv_time_init()`. Risk is mostly boot-critical initialization failure: `arch_timer_get_rate()` returning zero triggers a panic.
