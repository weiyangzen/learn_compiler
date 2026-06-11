# Research: sources/bpf-next/drivers/thermal/sun8i_thermal.c

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/sun8i_thermal.c`
- Purpose/integration: Allwinner THS driver supporting multiple SoC generations with per-SoC formulas, efuse-based calibration, optional SRAM bit workaround, IRQ-driven zone updates, and multiple thermal zones/hwmon instances.
- Key points/risks/study: Main abstractions are `ths_thermal_chip` and `ths_device`; SoC descriptors supply sensor count, resource requirements, calibration/init/IRQ/temp callbacks, while common code handles clocks/resets/regmap/nvmem and zone registration. Risks: `clk_set_rate(tmdev->mod_clk, 24000000)` is called unconditionally even for chips without `mod_clk`, some zone registration failures are intentionally ignored and leave partial functionality, and calibration failures are sometimes softened to warnings, reducing accuracy silently.
