# Research: sources/bpf-next/drivers/platform/x86/lenovo/Kconfig

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/Kconfig`
Purpose: Kconfig menu for Lenovo x86 platform drivers. Important configuration: high-level drivers such as `IDEAPAD_LAPTOP`, `THINKPAD_ACPI`, `THINKPAD_LMI`, `LENOVO_WMI_*`, `LENOVO_YMC`, `YOGABOOK`, and `YT2_1380`, with many subsystem dependencies (`ACPI_WMI`, `INPUT`, `RFKILL`, `BACKLIGHT_CLASS_DEVICE`, `FW_ATTR_CLASS`, etc.) and selected helpers like `INPUT_SPARSEKMAP`, `LEDS_CLASS`, and `ACPI_PLATFORM_PROFILE`. Integration role: defines which Lenovo modules build and which shared helper symbols get pulled in. Study notes: several hidden helper symbols (`LENOVO_WMI_CAPDATA/EVENTS/HELPERS`) exist only to compose higher-level modules.
