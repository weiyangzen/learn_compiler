# Research: sources/bpf-next/kernel/power/main.c

Source group: `group-003924-ccb306337d43`
Grouped report: `Docs/researches/groups/group-003924-ccb306337d43_research.md`

## `sources/bpf-next/kernel/power/main.c`
- Purpose: PM core glue for common sleep infrastructure, especially `/sys/power` setup, notifier chains, fs-sync helpers, suspend statistics, and shared transition helpers.
- Important symbols: `pm_restrict_gfp_mask()/pm_restore_gfp_mask()`, `lock_system_sleep()/unlock_system_sleep()`, `pm_sleep_fs_sync()`, `register_pm_notifier()`, `power_kobj`, `pm_async_enabled`, `filesystem_freeze_enabled`, `state_store()`, `wakeup_count`, `autosleep`, `suspend_stats`.
- Configuration and interfaces: boot params `pm_async=` and `pm_debug_messages`; sysfs attributes for `state`, `pm_async`, `wakeup_count`, `mem_sleep`, `sync_on_suspend`, `autosleep`, wake locks, PM test/debug flags, freeze timeout, and filesystem freezing; debugfs `suspend_stats`.
- Dependencies: consumes suspend/hibernate entry points from other power files, autosleep and wakeup-source APIs, ACPI for low-power S0 gating of some stats, workqueues for async fs sync, and notifier infrastructure.
- Integration role: central userspace control surface under `/sys/power` and shared runtime services used by both suspend and hibernate paths.
- Risks and study notes: `saved_gfp_count` makes GFP-mask restriction nestable but requires the transition mutex; `pm_sleep_fs_sync()` intentionally aborts on wakeup events; visibility of some statistics depends on ACPI state; `state_store()` routes `"disk"` directly into `hibernate()`.
