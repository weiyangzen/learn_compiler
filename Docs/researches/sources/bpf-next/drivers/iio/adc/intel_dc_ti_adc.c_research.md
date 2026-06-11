# Research: sources/bpf-next/drivers/iio/adc/intel_dc_ti_adc.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/intel_dc_ti_adc.c`
- Purpose: Intel Dollar Cove TI PMIC GPADC driver exposing VBAT plus three temperature-related channels, with calibrated processed VBAT output.
- Key symbols/config: ADC control bits live in `DC_TI_ADC_CNTL_REG`; `dc_ti_adc_sample()` follows documented timing by separating ADC enable, channel select, 25us delay, then start; VBAT processed conversion applies zero-scale error and gain-error corrections from `DC_TI_VBAT_ZSE_GE_REG`.
- Integration/deps: platform child of `intel_soc_pmic`, using parent regmap and IRQ, plus default IIO consumer maps for `"chtdc_ti_battery"`.
- Risks/study notes: only VBAT supports scale/processed output; BATTEMP requires enabling external bias and waiting 35ms before conversion; wait queue timeout is 5 seconds per vendor guidance, so stuck hardware can stall callers noticeably.
