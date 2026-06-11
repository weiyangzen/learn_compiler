# Research: sources/bpf-next/drivers/iio/adc/rohm-bd79112.c

Source group: `group-001934-86df434ddee7`
Grouped report: `Docs/researches/groups/group-001934-86df434ddee7_research.md`

## `sources/bpf-next/drivers/iio/adc/rohm-bd79112.c`
- Combined SPI ADC/GPIO driver for the ROHM BD79112 signal monitoring hub. Up to 32 multiplexed pins can be exposed as ADC inputs, GPIOs, or a mixture of both.
- The transport layer is a custom regmap backed by bespoke SPI read/write framing: ADC and register reads use a two-transfer message with chip-select toggling, while register writes use a single 16-bit command. `bd79112_reg_read()` treats ADC channels as read-only “registers”.
- IIO setup uses a generic single-ended channel allocator (`devm_iio_adc_device_alloc_chaninfo_se`) and a shared channel template. Any pins not claimed as ADC channels are converted into GPIOs using `gpio_valid_mask` plus a `gpio_chip` implementation that manipulates the BD79112 GPIO enable/value registers.
- Probe enables `vdd` and `iovdd`, prebuilds optimized SPI messages, optionally registers the ADC device, computes which pins remain as GPIOs, defaults those pins to GPI, and finally registers the GPIO chip.
- Integration depends on IIO ADC helper allocation, regmap caching, SPI optimized messages, and combined IIO/GPIO exposure from one physical device.
- Risks/study notes: ADC reads return the full 16-bit word from `read_rx`, but the driver never masks off `BD79112_ADC_STATUS_FLAG` or the unused bits before returning `IIO_CHAN_INFO_RAW`; reading a pin currently muxed as GPIO can therefore corrupt the reported raw value instead of surfacing a separate status/error. The design assumes pin muxing is static after probe; out-of-band GPIO register changes would make ADC results ambiguous.
