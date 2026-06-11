# Research: sources/bpf-next/drivers/iio/adc/sc27xx_adc.c

Source group: `group-001935-28a9461edaa5`
Grouped report: `Docs/researches/groups/group-001935-28a9461edaa5_research.md`

## `sources/bpf-next/drivers/iio/adc/sc27xx_adc.c`
- Purpose: Spreadtrum/Unisoc SC27xx PMIC ADC driver with per-variant scaling/calibration, raw reads, processed voltage reads, and writable scale selection.
- Important symbols/config: `sc27xx_adc_variant_data` captures PMIC-specific register layout, calibration graphs, default scale initialization, ratio mapping, and whether channel 30/31 require switching Vref to 3.5 V. Conversion math uses NVMEM calibration cells plus channel/scale-specific ratios.
- Dependencies/integration: parent regmap from the PMIC MFD, hardware spinlock for shared ADC arbitration, optional `vref` regulator, NVMEM cells `big_scale_calib`/`small_scale_calib`, and IIO direct mode.
- Risks: `big_scale_graph` and `small_scale_graph` are global mutable calibration state, so multiple devices/variants would share calibrated graphs rather than keeping per-device copies. `write_raw(IIO_CHAN_INFO_SCALE)` blindly updates `channel_scale[]` without validating that the requested scale is legal for the variant/channel.
- Study notes: processed values are not a simple `scale * raw`; they route through a calibrated piecewise-linear graph, then channel-specific attenuation ratios. Channel 20 intentionally exposes raw only.
