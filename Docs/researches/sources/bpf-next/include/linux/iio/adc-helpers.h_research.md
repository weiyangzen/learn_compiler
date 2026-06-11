# Research: sources/bpf-next/include/linux/iio/adc-helpers.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/adc-helpers.h`
- Purpose: generic IIO ADC firmware-property helpers.
- Important symbols: `iio_adc_device_num_channels()` and `devm_iio_adc_device_alloc_chaninfo_se()`.
- Dependencies/integration: depends on firmware property APIs and IIO channel specs; intended for drivers that synthesize channel tables from child `channel` firmware nodes.
- Risks: channel counting is firmware-topology dependent; callers must keep `max_chan_id`/template assumptions consistent with DT/ACPI data.
- Study notes: a utility layer for modern firmware-described ADC drivers.
