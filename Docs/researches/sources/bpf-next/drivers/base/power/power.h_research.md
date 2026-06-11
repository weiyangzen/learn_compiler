# Research: sources/bpf-next/drivers/base/power/power.h

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/power/power.h`
- Purpose: internal header for driver-core PM support, exposing init helpers, wake-IRQ types, sysfs hooks, DPM list helpers, and config-dependent stubs.
- Important symbols/config: `device_pm_init_common()`, `pm_runtime_early_init()`, `struct wake_irq`, wake-IRQ helpers, sysfs declarations, `device_pm_sleep_init()`, `device_pm_add()/remove()`, `to_device()`, `device_pm_init()`. Behavior changes substantially across `CONFIG_PM`, `CONFIG_PM_SLEEP`, and `CONFIG_BPF_SYSCALL`.
- Dependencies/integration: ties together the PM runtime layer, system-sleep orchestration in `main.c`, wakeup sysfs, and optional BPF wakeup-source hooks.
- Risks: many APIs degrade to no-ops or alternate semantics under disabled configs; callers must respect that this header is mostly internal glue, not a stable external contract.
- Study notes: use this as the map of cross-file PM entry points and feature stubs.
