# Research: sources/bpf-next/drivers/iio/adc/stmpe-adc.c

Source group: `group-001936-4fbe2c521ed6`
Grouped report: `Docs/researches/groups/group-001936-4fbe2c521ed6_research.md`

## `sources/bpf-next/drivers/iio/adc/stmpe-adc.c`
- Purpose: IIO ADC driver for the STMPE811 block, exposing voltage channels plus a temperature channel via completion-driven single conversions.
- Important symbols/configuration: `stmpe_adc` holds the STMPE handle, completion, active channel, and prebuilt channel array; `stmpe_read_voltage()` and `stmpe_read_temp()` kick conversions and wait up to `STMPE_ADC_TIMEOUT`; `stmpe_adc_isr()` reads ADC or temperature data and completes waiters; DT property `st,norequest-mask` suppresses selected voltage channels.
- Dependencies: STMPE MFD core APIs (`stmpe_reg_*`, `stmpe_enable`, `stmpe811_adc_common_init`), platform IRQs named `STMPE_ADC` and optionally `STMPE_TEMP_SENS`, IIO direct mode.
- Integration role: child of the STMPE MFD; probe builds the IIO channel list from DT, initializes hardware, enables per-channel ADC interrupts, and registers the device.
- Risks: direct register writes generally ignore return values; temperature conversion relies on a threshold interrupt side effect; one shared `info->channel` plus mutex serializes access but makes concurrent reads impossible by design.
- Study notes: the temperature path is not raw sensor code reuse; it converts to milli-Celsius in-driver using a fixed formula. Read ISR and probe together to see how the two IRQ lines map onto one completion mechanism.
