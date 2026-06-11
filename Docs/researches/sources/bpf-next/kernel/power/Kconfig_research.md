# Research: sources/bpf-next/kernel/power/Kconfig

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/power/Kconfig`
- Purpose: power-management feature matrix for suspend, hibernation, autosleep, wakelocks, debug options, workqueue power efficiency, and energy model.
- Important symbols/config: `SUSPEND`, `HIBERNATION`, `PM_SLEEP`, `PM_AUTOSLEEP`, `PM_WAKELOCKS`, `DPM_WATCHDOG`, `WQ_POWER_EFFICIENT_DEFAULT`, `ENERGY_MODEL`.
- Dependency structure: major power features depend on architecture capability symbols like `ARCH_SUSPEND_POSSIBLE` / `ARCH_HIBERNATION_POSSIBLE`, and select supporting crypto, CRC, PM core, or CPU hotplug pieces as needed.
- Integration role: drives which source files in `kernel/power/` build and which runtime interfaces exist, including sysfs files mentioned in help text.
- Risks and study notes: several options materially change behavior rather than just exposing features, especially `SUSPEND_SKIP_SYNC`, `PM_USERSPACE_AUTOSLEEP`, watchdog panic timeouts, and default workqueue power-efficiency mode.
