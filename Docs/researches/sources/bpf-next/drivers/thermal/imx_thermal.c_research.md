# Research: sources/bpf-next/drivers/thermal/imx_thermal.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/imx_thermal.c`
- Purpose: older i.MX6/i.MX7 thermal monitor driver with SoC-specific register layouts, calibration decoding, IRQ alarms, runtime PM, and optional legacy cpufreq cooling registration.
- Key symbols: `struct thermal_soc_data` abstracts register positions/masks; `imx_init_calib()` derives the temperature conversion formula (`c1/c2`) from fuse data; `imx_get_temp()` reads raw sample, converts it, updates dynamic alarm behavior for i.MX6Q, and re-enables IRQs below alarm; `imx_set_alarm_temp()` / `imx_set_panic_temp()` program hardware thresholds.
- Dependencies/integration: syscon/regmap phandles (`fsl,tempmon`, optionally `fsl,tempmon-data`), or nvmem cells; thermal zone registered with two trips (passive/critical); optional `cpufreq_cooling_register()` fallback when CPU DT lacks `#cooling-cells`.
- Risks/study notes: `trips[]` is file-global mutable state, so it is effectively shared across instances; some error paths in `imx_get_temp()` return before `pm_runtime_put()`, worth auditing; calibration path differs substantially between i.MX7D and i.MX6-family math.
