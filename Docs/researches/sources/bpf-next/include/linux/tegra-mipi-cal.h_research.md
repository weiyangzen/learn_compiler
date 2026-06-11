# Research: sources/bpf-next/include/linux/tegra-mipi-cal.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/tegra-mipi-cal.h`
- Purpose: provider/consumer API for Tegra MIPI calibration hardware.
- Important symbols: `struct tegra_mipi_device`, `struct tegra_mipi_ops`, provider registration `devm_tegra_mipi_add_provider()`, consumer acquisition and operation wrappers `tegra_mipi_request/free/enable/disable/start_calibration/finish_calibration`.
- Dependencies: platform device/device-tree types are referenced but not included here, implying inclusion ordering requirements elsewhere.
- Integration role: calibration controller drivers register an ops table; client drivers request a MIPI calibration device by DT node and drive a small enable/calibrate/finish lifecycle.
- Risks/study notes: the header only declares wrappers, so study should confirm whether wrappers validate `ops` and balance enable/disable properly; missing direct includes for referenced structs means compile users must already pull the right platform/OF headers.
