# Research: sources/bpf-next/drivers/iio/adc/mt6577_auxadc.c

Source group: `group-001933-dfc0ba2c5fd2`
Grouped report: `Docs/researches/groups/group-001933-dfc0ba2c5fd2_research.md`

## `sources/bpf-next/drivers/iio/adc/mt6577_auxadc.c`
- Purpose: MediaTek SoC AUXADC MMIO driver for up to 16 voltage channels, with per-SoC quirks for calibration and global-idle polling.
- Important symbols/config: `struct mtk_auxadc_compatible` controls `sample_data_cali` and `check_global_idle`; `mt6577_auxadc_read()` drives the hardware sequence by clearing stale ready state, triggering sample, optionally polling global idle, then waiting for per-channel ready and returning 12-bit raw data; `mt6577_auxadc_read_raw()` converts sampled data to millivolts using `VOLTAGE_FULL_RANGE / AUXADC_PRECISE`.
- Dependencies: MMIO (`readl/writel`), polling helpers, clock framework, platform resources, simple PM ops.
- Integration role: SoC ADC block driver, not PMIC child; tied to device-tree compatibles such as `mt8173-auxadc`, `mt8186-auxadc`, `mt6765-auxadc`.
- Risks/study notes: `mt_auxadc_get_cali_data()` is a stub returning raw data unchanged despite a compatibility flag suggesting calibration support; clock enable/disable is split across probe, suspend/resume, and cleanup, so power sequencing matters; only processed values are exposed, not raw counts.
