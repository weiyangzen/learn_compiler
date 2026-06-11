# Research: sources/bpf-next/drivers/thermal/rockchip_thermal.c

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/rockchip_thermal.c`
- Purpose/integration: Large multi-SoC Rockchip TSADC driver with per-SoC register programming, code/temp lookup tables, alarm/tshut programming, optional GRF access, nvmem trim ingestion, multiple thermal zones, and manual hwmon registration.
- Key points/risks/study: Main abstractions are `chip_tsadc_table`, `rockchip_tsadc_chip`, `rockchip_thermal_data/sensor`; table interpolation (`rk_tsadcv2_*`), SoC-specific init/control/alarm/tshut ops, DT parsing (`rockchip,hw-tshut-*`, `rockchip,grf`), and optional trim conversion via `get_trim_code`. Risks: `rockchip_configure_from_dt()` ignores the return from `rockchip_get_trim_configuration()`, `rockchip_thermal_get_temp()` subtracts trim even if raw read failed, and SoC support correctness depends on matching the right table/mask/sort mode combo.
