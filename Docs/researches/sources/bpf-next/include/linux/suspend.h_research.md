# Research: sources/bpf-next/include/linux/suspend.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/suspend.h`
- Purpose: public PM sleep/hibernation interface for platform code and subsystems: suspend states, platform ops, PM notifier hooks, wakeup helpers, and debug/stat reporting.
- Important symbols/config: `suspend_state_t` values (`PM_SUSPEND_*`), `platform_suspend_ops`, `platform_s2idle_ops`, `platform_hibernation_ops`; global flags encode firmware/platform involvement; behavior is heavily gated by `CONFIG_SUSPEND`, `CONFIG_HIBERNATION`, `CONFIG_PM_SLEEP`, `CONFIG_PM_SLEEP_DEBUG`, and related configs.
- Dependencies/integration: pulls in swap/MM/freezer/PM headers; platform code registers ops via `suspend_set_ops()`, `s2idle_set_ops()`, `hibernation_set_ops()`, and drivers/users of PM events register PM notifiers or query helpers such as `pm_suspend_via_firmware()`.
- Risks/study notes: large numbers of stubbed fallbacks mean call sites must tolerate `-ENOSYS`, `false`, or no-op behavior when features are disabled. ABI-wise, this header mostly exposes stable enums/prototypes, but state-machine ordering comments matter because callbacks are expected to pair correctly across success and failure paths.
