# Research: sources/bpf-next/drivers/thermal/imx8mm_thermal.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/imx8mm_thermal.c`
- Purpose: i.MX8M TMU driver for v1 (`imx8mm`) and v2 (`imx8mp`) hardware, with calibration loaded from OCOTP/nvmem.
- Key symbols: `struct thermal_soc_data` selects sensor count/version/get_temp; `imx8mm_tmu_probe_set_calib_v1/v2()` decode fuse layouts into TMU calibration registers; `imx8mm_tmu_enable()` handles version-specific enable/ADC power-down bits.
- Dependencies/integration: uses clocks, platform MMIO, nvmem, `devm_thermal_of_zone_register()`, and optional hwmon sysfs export.
- Risks/study notes: v1 intentionally ignores a documented valid bit due to errata; v2 negative-temperature handling is sign-bit based and only safe within the explicitly bounded range; missing `nvmem-cells` is non-fatal but reduces accuracy.
