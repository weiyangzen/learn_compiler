# Research: sources/bpf-next/drivers/iio/adc/sun4i-gpadc-iio.c

Source group: `group-001936-4fbe2c521ed6`
Grouped report: `Docs/researches/groups/group-001936-4fbe2c521ed6_research.md`

## `sources/bpf-next/drivers/iio/adc/sun4i-gpadc-iio.c`
- Purpose: older Allwinner GPADC driver spanning direct ADC channels and thermal-sensor support, with runtime PM/autosuspend to preserve thermal responsiveness.
- Important symbols/configuration: `gpadc_data` describes SoC-specific temperature offset/scale and control bit layout; `sun4i_gpadc_iio` tracks ADC/temp IRQs, ignore flags, regmap, thermal registration, and no-IRQ mode; `sun4i_prepare_for_irq()` switches between ADC and touchscreen/thermal modes; channel tables differ for DT-only thermal-only A33 versus MFD-backed multi-channel variants.
- Dependencies: regmap/MMIO or parent MFD regmap, runtime PM, thermal framework, IIO maps, interrupt framework, optional `CONFIG_THERMAL_OF`.
- Integration role: dual-mode driver. It can probe from DT as a dedicated thermal/ADC block or as an MFD child for older SoCs, and may also register a thermal zone and hwmon map.
- Risks: mode switching requires fixed `mdelay()` delays, so ADC and thermal use interfere with each other; IRQ request flow relies on atomic ignore flags to avoid races during initial disable; runtime suspend must not be overly aggressive or temperature reads stall.
- Study notes: this file is really “ADC plus thermal multiplexer state machine”. Follow `probe_dt` vs `probe_mfd`, then `sun4i_gpadc_read()` and runtime PM callbacks.
