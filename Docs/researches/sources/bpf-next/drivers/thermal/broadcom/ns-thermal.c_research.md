# Research: sources/bpf-next/drivers/thermal/broadcom/ns-thermal.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/broadcom/ns-thermal.c`
- Purpose: minimal Northstar thermal reader for Broadcom iProc systems.
- Important symbols: `PVTMON_CONTROL0`, `PVTMON_STATUS`, mode-selection bits, `ns_thermal_get_temp()`.
- Dependencies/integration: maps the device tree MMIO resource with `of_iomap()`, registers a single OF thermal zone, and uses thermal-zone slope/offset calibration for raw-code conversion.
- Risks/study notes: no explicit sample-validity handling is visible; resource management is partly manual (`of_iomap()` / `iounmap()` rather than devm); every temperature read also ensures the monitor is in temperature mode.
