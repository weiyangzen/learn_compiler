# Research: sources/bpf-next/drivers/cpufreq/imx6q-cpufreq.c

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/imx6q-cpufreq.c`
- Purpose: full cpufreq driver for i.MX6Q-family SoCs with coordinated clock-parent switching and regulator/OPP management.
- Important symbols: bulk clocks `clks[]`, regulators `arm_reg`/`pu_reg`/`soc_reg`, `freq_table`, `imx6_soc_volt`, `imx6q_set_target()`, speed-grading helpers `imx6q_opp_check_speed_grading()` / `imx6ul_opp_check_speed_grading()`, `imx6q_cpufreq_driver`.
- Hardware path: finds target OPP voltage, raises PU/SOC/ARM rails before upscaling, temporarily re-parents clocks around PLL1 reprogramming, sets ARM clock divider/rate, then lowers voltages on downscale.
- Dependencies: clock framework, regulators, OPP framework, NVMEM or OCOTP regmap fuse reads, cpufreq generic table verify/get/init, EM registration, generic suspend helper.
- Integration role: SoC driver registered as a platform driver; uses OPP-generated frequency tables and advertises cooling-device plus energy-model support.
- Risks: transition sequence is delicate and SoC-family-specific, especially i.MX6UL/ULL special handling. Error recovery after clock-rate failure only restores ARM voltage, not the full prior clock tree state. Voltage arrays derived from DT property `fsl,soc-operating-points` can fall back to coarse defaults.
- Study notes: this is the richest hardware driver in the subset. Read probe first to understand OPP/fuse setup, then `imx6q_set_target()` for the actual transition choreography.
