# Research: sources/bpf-next/drivers/soc/qcom/icc-bwmon.c

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/qcom/icc-bwmon.c`
- Purpose: Qualcomm bandwidth monitor driver that measures traffic and retunes bandwidth OPPs using interrupt-driven thresholds.
- Important symbols: `struct icc_bwmon`, per-hardware `icc_bwmon_data`, large regmap field tables for BWMON v4/v5, and runtime helpers `bwmon_start()`, `bwmon_intr()`, `bwmon_intr_thread()`, `bwmon_set_threshold()`.
- Dependencies/integration: uses MMIO via regmap/regmap-fields, PM OPP bandwidth APIs (`dev_pm_opp_find_bw_*`, `dev_pm_opp_set_opp()`), IRQs, DT compatibles, and tracepoints from `trace_icc-bwmon.h`.
- Risks: the driver depends on a valid bandwidth OPP table and correct `count_unit_kb`/sample window tuning per compatible; wrong values would skew scaling decisions. Shared IRQ handling is explicit and remove uses manual `free_irq()` to avoid teardown ordering issues.
- Study notes: only zone 1 and zone 3 interrupts are intentionally used. Thresholds are reprogrammed after every interrupt so the monitor tracks the next lower/higher OPP boundary rather than using fixed bandwidth bands.
