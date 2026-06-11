# Research: sources/bpf-next/drivers/iio/adc/exynos_adc.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/exynos_adc.c`
- Purpose: Samsung/Exynos family ADC driver supporting several register layouts (`v1`, `v2`, s3c64xx variants) behind per-SoC `exynos_adc_data` ops.
- Key symbols/config: `struct exynos_adc_data` carries channel count, PHY/clock needs, data mask, and hardware callbacks; `exynos_read_raw()` serializes manual conversions with a mutex and waits on an IRQ-backed completion; scale comes from `vdd` regulator voltage and resolution mask.
- Integration/deps: depends on platform IRQ/MMIO, clocks (`adc`, optional `sclk`), optional PMU syscon regmap for ADC PHY enable, regulator `"vdd"`, OF compatibles in `exynos_adc_match`, and child population via `of_platform_populate()`.
- Risks/study notes: ISR always reads `ADC_V1_DATX`, so register layout compatibility is assumed across supported versions; timeouts re-run `init_hw()` but do not fully reset software state; suspend disables regulator/clock without unpreparing them, resume only re-enables; raw conversions are single-threaded by mutex because completion/IRQ path would otherwise race.
