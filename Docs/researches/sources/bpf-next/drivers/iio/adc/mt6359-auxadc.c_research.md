# Research: sources/bpf-next/drivers/iio/adc/mt6359-auxadc.c

Source group: `group-001933-dfc0ba2c5fd2`
Grouped report: `Docs/researches/groups/group-001933-dfc0ba2c5fd2_research.md`

## `sources/bpf-next/drivers/iio/adc/mt6359-auxadc.c`
- Purpose: shared MediaTek PMIC AUXADC driver covering MT6357/58/59/6363/6373 variants, including standard ADC reads and special battery impedance paths.
- Important symbols/config: `struct mtk_pmic_auxadc_info` is the per-chip descriptor hub; `MTK_PMIC_IIO_CHAN`, `*_channels[]`, `*_ch_desc[]`, and `*_regs[]` encode channel metadata, request/readiness routing, resistor ratios, external GPIO muxing, and register layouts; `mt6359_auxadc_read_raw()` handles `RAW` and `SCALE`, dispatching VBAT/IBAT to chip-specific `read_imp()`.
- Dependencies: IIO core, `regmap`, device match data, MediaTek MFD/core regmap plumbing, dt-bindings channel enums, and `scoped_guard()` / cleanup helpers from newer kernel infrastructure.
- Integration role: platform child of a PMIC MFD; abstracts both PWRAP and SPMI access (`is_spmi`) and normalizes multiple PMIC generations behind one IIO driver and one OF match table.
- Risks/study notes: this file is heavily table-driven, so correctness depends on `scan_index` alignment between IIO channel arrays and `desc[]`; timeout handling is stateful (`timed_out`) and triggers full AUXADC reset on repeated failures; SPMI reads require special high-byte readiness polling; MT6363/6373 external VIN channels reuse a shared ADC result register with runtime GPIO/pullup selection, so sequencing bugs would corrupt readings.
