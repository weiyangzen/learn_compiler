# Research: sources/bpf-next/drivers/iio/adc/qcom-spmi-vadc.c

Source group: `group-001934-86df434ddee7`
Grouped report: `Docs/researches/groups/group-001934-86df434ddee7_research.md`

## `sources/bpf-next/drivers/iio/adc/qcom-spmi-vadc.c`
- Older Qualcomm SPMI voltage-ADC driver with probe-time calibration from four mandatory reference channels. It exposes per-DT channels as either raw ADC codes or processed physical values.
- `struct vadc_priv` owns the channel list, calibration graphs, optional polling mode, and synchronization. `vadc_chans[]` is a large unified channel catalog keyed directly by datasheet channel number and paired with scaling-function metadata.
- Conversion flow is `vadc_configure()` -> `vadc_set_state(true)` -> `VADC_CONV_REQ_SET` -> completion/poll wait -> `vadc_read_result()` -> `vadc_set_state(false)`. `vadc_measure_ref_points()` then populates both absolute and ratiometric `vadc_linear_graph` entries from `REF_1250MV`, `REF_625MV` or `SPARE1`, `VDD_VADC`, and `GND_REF`.
- DT child nodes can override `qcom,decimation`, `qcom,pre-scaling`, `qcom,hw-settle-time`, `qcom,avg-samples`, and `qcom,ratiometric`; otherwise defaults come from the static channel table and local parsing helpers.
- Integration leans heavily on `qcom-vadc-common` for scale conversion and generic DT decoding concepts, but this file owns the older per-conversion programming model and probe-time graph measurement.
- Risks/study notes: the driver hard-fails probe unless all reference channels are declared and readable, so DT omissions or transient reference-channel failures make the whole ADC unavailable. Field `are_ref_measured` is present but unused in the visible code.
