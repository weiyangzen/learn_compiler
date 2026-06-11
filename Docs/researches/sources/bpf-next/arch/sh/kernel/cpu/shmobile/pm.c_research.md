# Research: sources/bpf-next/arch/sh/kernel/cpu/shmobile/pm.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/shmobile/pm.c`
- Purpose: SH Mobile suspend glue; defines pre/post sleep notifier chains, supported sleep-mode bitmasks, on-chip RAM base selection, and the platform suspend entrypoint `sh_pm_enter()`.
- Integration: `sh_mobile_register_self_refresh()` copies common assembly entry/resume stubs plus board-specific self-refresh snippets into on-chip RAM, then extends `sh_mobile_sleep_supported`; `late_initcall(sh_pm_init)` installs `platform_suspend_ops` and cpuidle. Risk/study: tightly coupled to hard-coded MMIO addresses and the memory layout expected by `sleep.S`.
