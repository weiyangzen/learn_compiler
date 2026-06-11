# Research: sources/bpf-next/drivers/platform/loongarch/Kconfig

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/loongarch/Kconfig`
- Purpose: Kconfig menu for LoongArch platform-specific drivers, currently the generic Loongson laptop driver.
- Important symbols/config: `LOONGARCH_PLATFORM_DEVICES` defaults `y`; `LOONGSON_LAPTOP` depends on `ACPI_EC`, backlight, input, and `MACH_LOONGSON64`, and selects `ACPI_VIDEO` plus `INPUT_SPARSEKMAP`.
- Dependencies/config: tightly tied to ACPI laptop environments.
- Integration role: build gate for the single Loongson laptop driver.
- Risks: default-enabled on LoongArch may pull in the driver unexpectedly on broad configs.
- Study notes: selected symbols foreshadow the implementation: ACPI hotkeys + vendor backlight.
