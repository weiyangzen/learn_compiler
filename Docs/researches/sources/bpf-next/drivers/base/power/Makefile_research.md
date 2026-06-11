# Research: sources/bpf-next/drivers/base/power/Makefile

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/power/Makefile`
- Purpose: build map for `drivers/base/power`.
- Important symbols/config: `obj-$(CONFIG_PM)` selects `sysfs.o generic_ops.o common.o qos.o runtime.o wakeirq.o`; `CONFIG_PM_SLEEP` adds `main.o wakeup.o wakeup_stats.o`; `CONFIG_PM_TRACE_RTC`, `CONFIG_HAVE_CLK`, and KUnit configs add optional objects/tests. `ccflags-$(CONFIG_DEBUG_DRIVER) := -DDEBUG`.
- Dependencies/integration: reflects the split between always-on PM core pieces, sleep-specific orchestration, optional clock helpers, and KUnit coverage.
- Risks: build-time feature combinations matter; readers should not assume all referenced APIs exist in all configs.
- Study notes: use this file to understand which PM pieces are runtime-only vs system-sleep-only.
