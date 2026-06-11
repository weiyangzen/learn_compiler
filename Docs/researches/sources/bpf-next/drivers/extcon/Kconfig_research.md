# Research: sources/bpf-next/drivers/extcon/Kconfig

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/Kconfig`
- Purpose: top-level extcon menu and per-driver config switches.
- Important config: `EXTCON` builds the class core; each concrete driver adds platform-specific dependencies such as `I2C`, `GPIOLIB`, PMIC/MFD providers, `USB_ROLE_SWITCH`, `TYPEC`, `POWER_SUPPLY`, or `ACPI`.
- Integration/study notes: this file shows the subsystem split clearly: generic helpers (`ADC_JACK`, `GPIO`, `USB_GPIO`) versus PMIC/MUIC/type-C detector drivers. Some entries intentionally permit `COMPILE_TEST` to keep build coverage on non-native architectures.
