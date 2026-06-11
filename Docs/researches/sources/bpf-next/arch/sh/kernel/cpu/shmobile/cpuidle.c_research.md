# Research: sources/bpf-next/arch/sh/kernel/cpu/shmobile/cpuidle.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/shmobile/cpuidle.c`
- Purpose: registers a `cpuidle_driver` for SH Mobile with three advertised idle states (`C1` sleep, `C2` sleep+self-refresh, `C3` standby+self-refresh); `sh_mobile_setup_cpuidle()` clears `CPUIDLE_FLAG_UNUSABLE` based on `sh_mobile_sleep_supported`.
- Integration: all states enter through `cpuidle_sleep_enter()` and ultimately call `sh_mobile_call_standby()`. Risk/study: `allowed_mode` is hard-coded to `SUSP_SH_SLEEP`, so state selection appears to collapse to index 0 regardless of enabled flags; audit whether clock-dependency logic was intentionally stubbed.
