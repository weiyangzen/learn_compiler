# Research: sources/bpf-next/drivers/thermal/qcom/tsens.c

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/qcom/tsens.c`
- Purpose: common Qualcomm TSENS core: resource mapping, regmap-field allocation, calibration helpers, temperature conversion, trip programming, IRQ handling, DT match dispatch, thermal-zone registration, and debugfs.
- Important symbols/configuration: `tsens_irq_data`; calibration readers `tsens_read_calibration()`, `tsens_read_calibration_legacy()`, `compute_intercept_slope()`; conversion helpers `tsens_hw_to_mC()` / `tsens_mC_to_hw()`; `init_common()`; threaded IRQ handlers; `tsens_table`; `tsens_register()`.
- Dependencies/integration: depends on version-specific `tsens_plat_data` from sibling files, NVMEM/QFPROM, regmap/syscon, platform IRQs named `"uplow"`, `"critical"`, or `"combined"`, Linux thermal zones, and optional debugfs.
- Risks/study notes: `init_common()` mutates `priv->feat->has_watchdog`, but `feat` points at global platform data, so feature state is not per-instance; `tsens_remove()` removes `priv->debug_root`, which is the shared top-level `"tsens"` directory, so one device removal can tear down debugfs for all TSENS instances; older IP versions have shared threshold/interrupt limitations that the code explicitly works around.
