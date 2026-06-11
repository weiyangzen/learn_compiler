# Research: sources/bpf-next/drivers/iio/adc/ti-ads7950.c

Source group: `group-001937-53209c6620f2`
Grouped report: `Docs/researches/groups/group-001937-53209c6620f2_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-ads7950.c`
- Purpose: SPI IIO driver for the ADS7950-ADS7961 family, supporting direct per-channel reads, triggered-buffer scan mode, and a GPIO controller backed by ADC command bits.
- Important symbols/config: macro-generated channel tables cover 4/8/12/16-channel parts and 8/10/12-bit resolutions; `ti_ads7950_state` stores reusable SPI messages for ring scans and three-transfer single conversions plus GPIO configuration bitmasks.
- Data/control flow: scan mode builds a manual-channel command list in `tx_buf`; buffered capture relies on the device’s pipeline latency, so two dummy words are appended and pushed starting from `rx_buf[2]`; direct reads use a fixed 3-transfer sequence because the conversion result appears two frames after channel selection.
- Dependencies/integration: uses SPI word mode (`bits_per_word = 16`, `SPI_CS_WORD`), regulator-backed or ACPI-default reference voltage, IIO triggered buffers, and gpiolib hooks for 4 auxiliary GPIOs.
- Risks: GPIO get/set operations reuse the same SPI path and shared config state as ADC reads, so correctness depends on the mutex and on commands not being interleaved elsewhere; `indio_dev->num_channels` includes the timestamp channel, so scan-mask loops must rely on IIO helpers correctly ignoring it; cleanup paths are manual rather than devm-managed.
- Study notes: strong example of a combined ADC+GPIO SPI peripheral where command framing, conversion latency, and scan-buffer alignment dominate the implementation.
