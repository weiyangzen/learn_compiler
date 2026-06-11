# Research: sources/bpf-next/drivers/iio/adc/qcom-spmi-iadc.c

Source group: `group-001934-86df434ddee7`
Grouped report: `Docs/researches/groups/group-001934-86df434ddee7_research.md`

## `sources/bpf-next/drivers/iio/adc/qcom-spmi-iadc.c`
- Qualcomm SPMI current-ADC driver exposing two IIO current channels backed by internal and external sense resistors. Unlike the voltage ADC drivers, its read path already returns converted current values rather than raw ADC codes.
- `struct iadc_chip` stores regmap/base, optional polling mode, calibrated `gain`, per-channel `offset[]`, and sense-resistor values `rsense[]`. `iadc_update_offset()` performs the essential startup calibration by measuring dedicated gain/offset channels.
- Conversion programming is straightforward: `iadc_configure()` sets mode, channel, decimation, settle delay, averaging, enables the ADC, and asserts `IADC_CONV_REQ_SET`; `iadc_do_conversion()` waits for EOC, reads the 16-bit sample, then powers the block down.
- Probe validates peripheral type/subtype/revision, reads internal-resistor deviation from `IADC_NOMINAL_RSENSE`, honors optional DT property `qcom,external-resistor-micro-ohms`, resets the block, optionally requests IRQ wake support, and runs the offset/gain calibration before registering IIO.
- Integration is self-contained apart from regmap/IRQ/OF dependencies; unlike the Qualcomm VADC family it does not use `qcom-vadc-common`.
- Risks/study notes: `IIO_CHAN_INFO_RAW` returns computed current in microamps, not a hardware code, so consumers must not assume “raw” means ADC counts. `iadc_do_conversion()` itself is unlocked; correctness currently depends on callers holding `iadc->lock` or running during single-threaded probe.
