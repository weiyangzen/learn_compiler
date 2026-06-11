# Research: sources/bpf-next/drivers/iio/adc/intel_mrfld_adc.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/intel_mrfld_adc.c`
- Purpose: Basin Cove PMIC ADC driver performing single conversions through PMIC request/IRQ registers and exposing 9 mixed-type channels.
- Key symbols/config: `mrfld_adc_requests[]` maps IIO channel index to PMIC ADC request bits; `mrfld_adc_single_conv()` clears pending IRQs, waits for `BCOVE_GPADCREQ_BUSY` to clear, triggers a request with IRQ enable, then reads a 16-bit big-endian result.
- Integration/deps: platform child of Intel PMIC MFD using parent regmap, IRQ, and predefined IIO maps for battery and temperature consumers.
- Risks/study notes: request mapping contains repeated request bits for several logical channels, implying channel semantics are delegated to addressed result registers rather than request ID alone; completion timeout is 1 second; no scale/processed conversion is provided.
