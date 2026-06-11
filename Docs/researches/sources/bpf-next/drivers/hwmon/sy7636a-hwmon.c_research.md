# Research: sources/bpf-next/drivers/hwmon/sy7636a-hwmon.c

Source group: `group-001897-6ee6ed50d37f`
Grouped report: `Docs/researches/groups/group-001897-6ee6ed50d37f_research.md`

## `sources/bpf-next/drivers/hwmon/sy7636a-hwmon.c`
- Purpose: tiny hwmon frontend exposing the SY7636A PMIC thermistor readout as a temperature sensor.
- Important symbols: `sy7636a_read()` reads `SY7636A_REG_TERMISTOR_READOUT` through regmap and scales it to milliunits by multiplying by 1000.
- Dependencies/integration: Probe requires a parent regmap from the SY7636A MFD and successfully enables the `"vcom"` regulator before registering one read-only temp channel with thermal-zone support.
- Risks/study notes: If the parent regmap is absent, probe defers; there is no range checking or additional sensor metadata; the scaling assumes the raw register is already in degrees C.
