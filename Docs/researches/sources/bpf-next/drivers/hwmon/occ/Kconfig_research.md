# Research: sources/bpf-next/drivers/hwmon/occ/Kconfig

Source group: `group-001892-da64fe7972dd`
Grouped report: `Docs/researches/groups/group-001892-da64fe7972dd_research.md`

## `sources/bpf-next/drivers/hwmon/occ/Kconfig`
- Purpose: Kconfig entries for IBM OCC hwmon support, split into transport-specific frontends for POWER8 over I2C and POWER9 over SBE/FSI, both selecting common `SENSORS_OCC`.
- Important symbols/configuration: `SENSORS_OCC_P8_I2C` depends on `I2C`; `SENSORS_OCC_P9_SBE` depends on `FSI_OCC`; hidden `SENSORS_OCC` builds shared code.
- Integration role: defines the feature toggles that cause the common OCC parsing/sysfs layer and one or both transport drivers to build.
- Risks/study notes: module names are transport-specific (`occ-p8-hwmon`, `occ-p9-hwmon`), while common code is not directly user-selectable.
