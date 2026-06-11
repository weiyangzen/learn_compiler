# Research: sources/bpf-next/drivers/power/reset/vexpress-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/vexpress-poweroff.c`
Purpose: Versatile Express reset/poweroff support with shared global device selection.

Important symbols/config: OF compatibles distinguish shutdown, reset, and reboot functions; `vexpress_reset_do()` writes `0` to a VExpress config regmap and waits; restart uses a notifier, poweroff uses global `pm_power_off`, and an `active` sysfs attribute chooses which reset device is currently active.

Dependencies/integration: VExpress config regmap helper, reboot notifier chain, sysfs device attributes, and legacy `pm_power_off`.

Risks/study notes: multiple matched devices share global state (`vexpress_power_off_device`, `vexpress_restart_device`, refcounted notifier), so role selection is intentionally centralized and somewhat stateful.
