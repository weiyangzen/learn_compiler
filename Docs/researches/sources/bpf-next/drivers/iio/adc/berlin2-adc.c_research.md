# Research: sources/bpf-next/drivers/iio/adc/berlin2-adc.c

Source group: `group-001930-088e23a9107a`
Grouped report: `Docs/researches/groups/group-001930-088e23a9107a_research.md`

## `sources/bpf-next/drivers/iio/adc/berlin2-adc.c`
Purpose: Marvell Berlin2 ADC driver providing direct voltage reads and one processed temperature channel, backed by a syscon-managed ADC/temperature-sensor block and two separate IRQ lines.

Important symbols/configuration:
- `BERLIN2_SM_CTRL`, `BERLIN2_SM_ADC_STATUS`, `BERLIN2_SM_TSEN_STATUS`, and related bitfields define separate ADC and TSEN control paths.
- `struct berlin2_adc_priv` uses a shared waitqueue/flag/data slot for both ADC and temperature-sensor reads.
- Channel 6 is exposed as `IIO_TEMP` with `IIO_CHAN_INFO_PROCESSED`; conversion is `((temp * 100000) / 264 - 270000)` after sign-adjusting 12-bit data.

Dependencies and integration:
- Uses `syscon_node_to_regmap(of_get_parent(...))`, so the ADC lives in a larger shared system-manager register space.
- Two named IRQs are required: `"adc"` and `"tsen"`.
- Direct-mode only; timestamp channel exists in `channels[]` but no buffered path is implemented.

Risks:
- ADC and TSEN share one `data_available` flag and one `data` slot; mutex serialization avoids overlap, but future parallel expansion would need care.
- Temperature-sensor configuration uses hardcoded trim and settling values with no DT tuning.
- The timestamp channel is present despite lack of buffer support, which is unusual and worth checking against userspace expectations.

Study notes:
- The file is short and split cleanly into `berlin2_adc_read()` and `berlin2_adc_tsen_read()`.
- Because it uses syscon parent registers, this driver should be studied together with its parent MFD/syscon binding if broader integration matters.
