# Research: sources/bpf-next/drivers/gpu/host1x/tegra114-mipi.c

Source group: `group-001848-093153e0dda6`
Grouped report: `Docs/researches/groups/group-001848-093153e0dda6_research.md`

## `sources/bpf-next/drivers/gpu/host1x/tegra114-mipi.c`
- Tegra MIPI calibration/pad-power provider for multiple SoCs. It exposes `tegra_mipi_ops` (`enable`, `disable`, `start_calibration`, `finish_calibration`) and registers through `devm_tegra_mipi_add_provider()`.
- Key structure is `struct tegra_mipi_soc`: per-SoC pad layout, clock-lane presence, bias settings, and calibration constants. `tegra114_mipi_start_calibration()` programs pad registers, selects active pads from `mipidev->pads`, starts hardware calibration, then `tegra114_mipi_finish_calibration()` polls `MIPI_CAL_STATUS`.
- Integration is DT-driven via `tegra_mipi_of_match[]`; `probe()` maps MMIO, gets a prepared clock, and stores provider state. Risks/study notes: start/finish split clock+mutex lifetime across two calls, so callers must pair them correctly; `usage_count` can underflow on mismatched disable; `tegra114_mipi_power_down()` enables the clock but never visibly disables it in this file, which is worth verifying.
