# Research: sources/bpf-next/kernel/power/suspend_test.c

Source group: `group-003924-ccb306337d43`
Grouped report: `Docs/researches/groups/group-003924-ccb306337d43_research.md`

## `sources/bpf-next/kernel/power/suspend_test.c`
- Purpose: boot-time suspend self-test using RTC wake alarms, mainly for sanity-checking supported suspend states.
- Important symbols: `suspend_test_start()`, `suspend_test_finish()`, `setup_test_suspend()`, `test_wakealarm()`, `test_suspend()`, `test_repeat_count_max/current`.
- Configuration and interfaces: boot param `test_suspend=<state>[,N]`; states are matched against `pm_labels`; runs as `late_initcall`.
- Dependencies: RTC class/device APIs, `pm_suspend()`, jiffies-based timing, and PM state labels exposed by `suspend.c`.
- Integration role: optional validation harness layered on top of the normal suspend path, not a separate mechanism.
- Risks and study notes: timing uses jiffies and warns if a phase exceeds 10 seconds, which is intentionally crude; fallback order is `mem -> standby -> s2idle` if earlier states fail; it only works if a wakealarm-capable RTC with wakeup support is available.
