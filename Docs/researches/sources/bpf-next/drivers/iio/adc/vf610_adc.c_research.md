# Research: sources/bpf-next/drivers/iio/adc/vf610_adc.c

Source group: `group-001938-ae628ffcd70a`
Grouped report: `Docs/researches/groups/group-001938-ae628ffcd70a_research.md`

## `sources/bpf-next/drivers/iio/adc/vf610_adc.c`
- Purpose: IIO platform driver for Freescale/NXP VF610/i.MX6SX ADC blocks, supporting direct reads, triggered-buffer capture, conversion-mode control, and a temperature channel.
- Important symbols/config: `struct vf610_adc` holds MMIO/clock/regulator state plus completion and scan buffer; `struct vf610_adc_feature` caches mode, divider, averaging, resolution, and sample-time choices. Register programming is split across `vf610_adc_cfg_post_set()`, `vf610_adc_sample_set()`, `vf610_adc_cfg_set()`, and `vf610_adc_hw_init()`.
- Dependencies: platform bus, OF match (`fsl,imx6sx-adc`, `fsl,vf610-adc`), clock/regulator APIs, IIO core/buffer/trigger helpers, IRQ completion flow, firmware properties `fsl,adck-max-frequency` and `min-sample-time`.
- Integration role: exposes per-channel raw voltage reads, scale/sample-frequency attributes, `conversion_mode` enum sysfs control, and buffered one-hot scan capture with timestamps.
- Risks: temperature conversion uses fixed `VF610_VTEMP25_3V3` calibration constants even though `vref_uv` is runtime-read; `vf610_write_raw()` updates sampling configuration without taking `info->lock`; sample-rate table depends on `max_adck_rate` firmware data and defaults conservatively if absent.
- Study notes: rate computation is hardware-specific and worth tracing first (`vf610_adc_calculate_rates()`); suspend/resume fully disables regulator/clock and re-runs hardware init on resume.
