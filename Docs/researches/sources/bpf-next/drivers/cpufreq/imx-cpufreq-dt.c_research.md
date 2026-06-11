# Research: sources/bpf-next/drivers/cpufreq/imx-cpufreq-dt.c

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/imx-cpufreq-dt.c`
- Purpose: i.MX-specific front-end that configures SoC constraints and then instantiates the generic `cpufreq-dt` driver.
- Important symbols: `imx7ulp_get_intermediate()`, `imx7ulp_target_intermediate()`, `imx7ulp_data`, `imx_cpufreq_dt_probe()`, `cpufreq_opp_token`.
- Dependencies: clocks, NVMEM fuses (`speed_grade`), OPP supported-hw filtering, device tree machine compatibility, `cpufreq-dt` platform data for intermediate clock switching on i.MX7ULP.
- Integration role: selects supported OPPs based on fuse-derived speed grade and market segment, or supplies intermediate-clock callbacks for i.MX7ULP, then registers a child `"cpufreq-dt"` platform device.
- Risks: fuse decoding is SoC-specific and branchy; wrong masks/shifts would hide or expose unsupported OPPs. The code assumes `cpu-supply` exists and only handles CPU0.
- Study notes: this file is mostly policy wiring around OPP tables, not frequency-switch hardware logic itself.
