# Research: sources/bpf-next/kernel/power/suspend.c

Source group: `group-003924-ccb306337d43`
Grouped report: `Docs/researches/groups/group-003924-ccb306337d43_research.md`

## `sources/bpf-next/kernel/power/suspend.c`
- Purpose: suspend-to-RAM / standby / s2idle orchestration, including platform callbacks, state exposure, debug test stages, and the main `pm_suspend()` path.
- Important symbols: `pm_states`, `mem_sleep_states`, `mem_sleep_current`, `suspend_set_ops()`, `s2idle_set_ops()`, `suspend_devices_and_enter()`, `pm_suspend()`, `enter_state()`, `suspend_prepare()`, `suspend_enter()`.
- Configuration and interfaces: boot param `mem_sleep_default=`; uses `/sys/power/state` and `/sys/power/mem_sleep` wiring from `main.c`; `CONFIG_PM_DEBUG` adds staged test sleeps.
- Dependencies: platform suspend ops, optional s2idle ops, notifier chain, process freezer, fs sync/freezing, device PM (`dpm_*`), syscore suspend, wakeup detection, and CPU idle/hotplug helpers.
- Integration role: the non-hibernation half of system sleep. It provides the generic transition skeleton reused by sysfs entry points and by `user.c`’s `SNAPSHOT_S2RAM`.
- Risks and study notes: `PM_SUSPEND_MEM` is translated to `mem_sleep_current`; s2idle and platform suspend have different callback families and wakeup rules; repeated suspend attempts can occur via `platform_suspend_again()`; lock ordering centers on `system_transition_mutex`.
