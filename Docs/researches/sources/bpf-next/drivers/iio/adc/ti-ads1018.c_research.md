# Research: sources/bpf-next/drivers/iio/adc/ti-ads1018.c

Source group: `group-001936-4fbe2c521ed6`
Grouped report: `Docs/researches/groups/group-001936-4fbe2c521ed6_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-ads1018.c`
- Purpose: SPI IIO driver for TI ADS1018/ADS1118 with one-shot direct reads, optional DRDY-backed own trigger, buffered one-hot continuous conversion, and a temperature channel.
- Important symbols/configuration: `ads1018_chip_info` carries channel tables, data-rate tables, PGA-to-gain mappings, and temperature scale; `ads1018_single_shot()` writes config, waits a calculated delay, then reads conversion; trigger support locks the SPI bus and holds CS asserted so the DRDY/MISO multiplexed line stays valid; per-channel writable state is `chan_data[].pga_mode` and `.data_rate_mode`.
- Dependencies: SPI, optional `drdy` GPIO/IRQ or `spi->irq`, IIO trigger + triggered buffer, big-endian sample handling.
- Integration role: newer driver designed around the ADS1018/1118 protocol quirks, especially DRDY sharing a pin with SPI signaling.
- Risks: buffered mode is one-hot only; CS-hold/SPI-bus-lock sequencing is delicate; direct reads always use the maximum hardware data rate for delay calculation rather than the configured per-channel rate, which is intentional for latency but worth noting; the file contains duplicate static channel-array names for ADS1018 vs ADS1118, so symbol naming must stay distinct in source or compile will fail if not already corrected upstream.
- Study notes: focus on `ads1018_trigger_setup()`, `ads1018_set_trigger_state()`, and `ads1018_single_shot()`; those explain why this driver is more complex than the other small TI SPI ADC drivers.
