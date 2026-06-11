# Research: sources/bpf-next/drivers/platform/x86/hp/Kconfig

Source group: `group-003084-d40ce43392f5`
Grouped report: `Docs/researches/groups/group-003084-d40ce43392f5_research.md`

## `sources/bpf-next/drivers/platform/x86/hp/Kconfig`
- Purpose: Kconfig menu for HP-specific x86 platform drivers.
- Important symbols/config: `X86_PLATFORM_DRIVERS_HP` gates the submenu; selectable drivers are `HP_ACCEL`, `HP_WMI`, `TC1100_WMI`, `HP_BIOSCFG`.
- Dependencies/integration: expresses subsystem requirements and selects shared kernel facilities, notably `SENSORS_LIS3LV02D`, LEDs, `POWER_SUPPLY`, `INPUT_SPARSEKMAP`, `ACPI_PLATFORM_PROFILE`, `HWMON`, `FW_ATTR_CLASS`, and `NLS`.
- Risks/study notes: `default m` means these tend to build as modules by default; `HP_BIOSCFG` is intentionally WMI-only and targets newer HP firmware-management flows, distinct from `hp-wmi`.
