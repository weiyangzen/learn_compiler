# Research: sources/bpf-next/drivers/misc/amd-sbi/Kconfig

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/amd-sbi/Kconfig`
Purpose: configuration for AMD sideband RMI/APML support and optional hwmon exposure.
Important symbols: `CONFIG_AMD_SBRMI_I2C` builds the core I2C/I3C driver; `CONFIG_AMD_SBRMI_HWMON` layers a hwmon interface on top.
Dependencies: `I3C_OR_I2C`, `ARM || ARM64 || COMPILE_TEST`, `REGMAP_I2C`, optionally `REGMAP_I3C`, and `HWMON`.
Integration role: controls whether the out-of-band BMC-facing management path is available and whether userspace also gets a sensor view.
Risks: name `AMD_SBRMI_I2C` is broader than the implementation because it also supports I3C.
Study notes: the hwmon option enforces a built-in/module linkage constraint with HWMON.
