# Research: sources/bpf-next/drivers/watchdog/Kconfig

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/Kconfig`
- Purpose: Kconfig menu for the watchdog framework, its core features, pretimeout governors, and a very large set of hardware/software watchdog drivers.
- Core configuration: `WATCHDOG` gates the subsystem; `WATCHDOG_CORE` enables the shared framework; `WATCHDOG_NOWAYOUT`, `WATCHDOG_HANDLE_BOOT_ENABLED`, `WATCHDOG_OPEN_TIMEOUT`, `WATCHDOG_SYSFS`, and `WATCHDOG_HRTIMER_PRETIMEOUT` tune framework behavior.
- Pretimeout governance: `WATCHDOG_PRETIMEOUT_GOV`, the governor selection tristates, and the default-governor `choice` determine whether watchdog pretimeout events map to noop/panic behavior.
- Driver selection pattern: most drivers `select WATCHDOG_CORE`, add platform-specific `depends on`, and document module names. Some are `bool` because modularization is impossible or unsafe on that platform.
- Dependencies/integration: architecture sections mirror `drivers/watchdog/Makefile`; Kconfig symbols directly control object inclusion and sometimes secondary selects such as `REGMAP`, `RESET_CONTROLLER`, `MFD_SYSCON`, or `ACPI_WATCHDOG`.
- Risks: dependency expressions are nontrivial and determine build visibility and link composition. A few defaults are architecture-conditional (`default ARCH_*`, `default y if ...`), which affects defconfig behavior materially.
- Study notes: this file is the authoritative source for driver availability and framework feature knobs; pair each `CONFIG_*` with `drivers/watchdog/Makefile` to understand final object composition.
