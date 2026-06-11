# Research: sources/bpf-next/drivers/iio/adc/sun20i-gpadc-iio.c

Source group: `group-001936-4fbe2c521ed6`
Grouped report: `Docs/researches/groups/group-001936-4fbe2c521ed6_research.md`

## `sources/bpf-next/drivers/iio/adc/sun20i-gpadc-iio.c`
- Purpose: simple GPADC IIO driver for newer Allwinner SoCs (D1/T113/R329) with single-shot reads and optional buffered channel definitions generated from firmware.
- Important symbols/configuration: `sun20i_gpadc_iio` keeps MMIO base, completion, last configured channel, and a mutex; `sun20i_gpadc_adc_read()` programs channel enable and IRQ enable, starts ADC, waits up to 10 ms, and reads `SUN20I_GPADC_CH_DATA(chan)`; scale is fixed at `1800mV / 2^12`.
- Dependencies: raw MMIO `readl/writel`, bus clock, reset control, interrupt, IIO helper `devm_iio_adc_device_alloc_chaninfo_se()` for firmware-described single-ended channels.
- Integration role: standalone platform ADC driver matched by `allwinner,sun20i-d1-gpadc`.
- Risks: no explicit ADC disable after a read; IRQ handler clears all data interrupt bits unconditionally; channel caching (`last_channel`) avoids redundant setup but assumes stable one-request-at-a-time behavior enforced by the mutex.
- Study notes: compact file. The main behavior is “configure channel once, trigger conversion, wait for IRQ, read register”.
