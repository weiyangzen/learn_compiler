# Research: sources/bpf-next/drivers/iio/adc/ti-ads7138.c

Source group: `group-001937-53209c6620f2`
Grouped report: `Docs/researches/groups/group-001937-53209c6620f2_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-ads7138.c`
- Purpose: I2C IIO driver for ADS7128/ADS7138 8-channel ADCs with direct readout, programmable sampling/oversampling, min/max/recent statistics, and threshold events.
- Important symbols/config: custom opcode-based I2C helpers (`BLOCK_READ`, `BLOCK_WRITE`, `SET_BIT`, `CLEAR_BIT`) implement the device protocol; sampling-frequency and oversampling tables are exposed through `read_avail`; channels share one `ads7138_events[]` threshold event description.
- Data/control flow: `ads7138_init_hw()` resets the chip, switches to auto-conversion, enables statistics and digital window comparator, enables all channels in auto sequence, and starts sequencing; raw/peak/trough reads simply fetch 16-bit little-endian statistics registers.
- Dependencies/integration: requires an `avdd` regulator for scale; optional IRQ enables event reporting via `iio_push_event`; runtime PM only toggles auto/manual conversion mode and does not power regulators itself.
- Risks: probe hardcodes `indio_dev->num_channels` to 8 regardless of chip-data `channel_num`, so current compatible differentiation is nominal only; event-threshold packing is nontrivial because threshold bits are split across two registers; no mutex is used for read-only paths, so only RMW writes are serialized.
- Study notes: a compact example of an opcode-driven I2C ADC where IIO events map directly onto device-side window-comparator hardware rather than software polling.
