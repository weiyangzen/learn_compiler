# Research: sources/bpf-next/drivers/input/touchscreen/colibri-vf50-ts.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/colibri-vf50-ts.c`
- Purpose: platform driver for the Toradex Colibri VF50 4-wire resistive touchscreen using GPIO plate driving plus 4 IIO ADC channels.
- Important symbols: `struct vf50_touch_device`; `adc_ts_measure()` averages `COLI_TOUCH_NO_OF_AVGS`; `vf50_ts_irq_bh()` does the main sampling loop and derives pseudo-pressure from `z1/z2`; `vf50_ts_enable_touch_detection()` flips pinctrl to idle state for pull-up based pen detection.
- Configuration/dependencies: requires exactly 4 ADC channels from `iio_channel_get_all()`, GPIOs `xp/xm/yp/ym`, an IRQ, and DT property `vf50-ts-min-pressure`; depends on GPIO, IIO, pinctrl PM state switching, and input core.
- Integration role: `probe()` wires resources, registers an input device with `ABS_X/ABS_Y/ABS_PRESSURE`, and uses a threaded IRQ only; `open()` enables detection, `close()` stops the sampling loop and synchronizes IRQ completion.
- Risks/study notes: pressure range is ad hoc (`2000 - val_p`) while input capability advertises pressure max `VF_ADC_MAX`; first sample is always discarded to mask startup instability; repeated pinctrl/GPIO mode changes are timing-sensitive and failures from `pinctrl_pm_select_*()` are ignored.
