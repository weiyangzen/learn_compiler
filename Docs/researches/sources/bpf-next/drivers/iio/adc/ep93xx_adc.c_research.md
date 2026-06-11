# Research: sources/bpf-next/drivers/iio/adc/ep93xx_adc.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/ep93xx_adc.c`
- Purpose: simple direct-mode IIO ADC driver for Cirrus EP93xx SoCs; conversion is polled because reading `EP93XX_ADC_RESULT` itself triggers conversion and timing constraints make IRQ mode impractical.
- Key symbols/config: `ep93xx_adc_priv` caches MMIO base, clock, last channel, mutex; `EP93XX_ADC_CH()` defines 8 voltage channels with raw/scale/offset support; `ep93xx_adc_delay()` switches between `usleep_range()` and busy `udelay()` depending on `CONFIG_HIGH_RES_TIMERS`.
- Integration/deps: uses platform MMIO resource, common clock framework, OF match `"cirrus,ep9301-adc"`, and registers an `INDIO_DIRECT_MODE` IIO device.
- Risks/study notes: channel switching requires IRQs disabled around the SW unlock/write sequence; hardcoded settle/conversion delays assume selected clock divisor; busy-wait fallback can burn CPU; channel numbering for channels 5-7 is explicitly arbitrary per comment.
