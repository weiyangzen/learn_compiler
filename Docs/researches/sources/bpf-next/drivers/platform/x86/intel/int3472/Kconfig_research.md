# Research: sources/bpf-next/drivers/platform/x86/intel/int3472/Kconfig

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/int3472/Kconfig`
- Purpose: config for Intel Skylake `INT3472` camera power-controller support.
- Important configuration: depends on ACPI/common clock/I2C/GPIOLIB/LEDS/REGULATOR and selects `MFD_CORE`, `REGMAP_I2C`.
- Integration role: covers both discrete GPIO-controlled designs and TPS68470 PMIC-backed designs, including ChromeOS vs Windows paths.
- Risks/study notes: help text explicitly warns that some ChromeOS systems require built-in (`Y`) availability because dependent devices need early OpRegion support.
