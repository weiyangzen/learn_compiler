# Research: sources/bpf-next/drivers/iio/adc/industrialio-adc.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/industrialio-adc.c`
- Purpose: helper library function that allocates and fills `iio_chan_spec` arrays for single-ended ADC channel child nodes discovered from firmware.
- Key symbols/config: `devm_iio_adc_device_alloc_chaninfo_se()` uses `iio_adc_device_num_channels()`, allocates with `devm_kcalloc()`, iterates named child nodes `"channel"`, reads each `reg`, and clones a template `iio_chan_spec` with just `.channel` overridden.
- Integration/deps: exported as `EXPORT_SYMBOL_NS_GPL(..., "IIO_DRIVER")` for other ADC drivers; depends on generic fwnode/property APIs and the public `linux/iio/adc-helpers.h` interface.
- Risks/study notes: helper preserves manifest order from firmware iteration and does not sort channels; it only supports single-ended channel IDs and optional max-ID range checking; it returns `-ENOENT` when no channel nodes exist, which callers must treat distinctly from fatal parse errors.
