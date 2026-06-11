# Research: sources/bpf-next/drivers/reset/Kconfig

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/Kconfig`
Purpose: Top-level build-time menu for the reset-controller subsystem and all concrete reset controller drivers under `drivers/reset`.

Important symbols/configuration: `ARCH_HAS_RESET_CONTROLLER` gates default enablement of `RESET_CONTROLLER`; individual `CONFIG_RESET_*` entries encode architecture dependencies, `COMPILE_TEST` coverage, default selection policy, and secondary `select` relationships such as `AUXILIARY_BUS`, `REGMAP_MMIO`, `MFD_SYSCON`, or `RESET_SIMPLE`.

Dependencies/integration: This file is the feature matrix for the directory `Makefile`; the `source` statements delegate submenus to vendor subdirectories (`amlogic`, `hisilicon`, etc.).

Risks/study notes: Some entries are early-boot critical and default to `y` on target arches, while others are auxiliary/module oriented. A few help texts reveal design expectations, such as `RESET_SIMPLE` serving contiguous bit-toggling controllers and several drivers being auxiliary-bus children rather than plain platform devices.
