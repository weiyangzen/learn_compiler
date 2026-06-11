# Research: sources/bpf-next/include/linux/iio/adc/ad_sigma_delta.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/adc/ad_sigma_delta.h`
- Purpose: shared support API for Analog Devices sigma-delta ADC drivers.
- Important symbols: `enum ad_sigma_delta_mode`, `struct ad_sd_calib_data`, callback table `struct ad_sigma_delta_info`, state carrier `struct ad_sigma_delta`, inline wrappers for optional callbacks, and core APIs for register I/O, reset, single conversion, calibration, init, buffer/trigger setup, and trigger validation.
- Dependencies/integration: depends on SPI, IIO triggers/devices, GPIO ready lines, optional SPI offload, DMA alignment assumptions, and completion/IRQ synchronization.
- Risks: this is a semi-framework. Driver callbacks must honor expectations around channel selection, status append, slot mapping, and single-conversion cleanup. Buffer fields are alignment-sensitive for DMA/coherency.
- Study notes: understand `ad_sigma_delta_info` first; it defines what the shared library owns versus what chip drivers must supply.
