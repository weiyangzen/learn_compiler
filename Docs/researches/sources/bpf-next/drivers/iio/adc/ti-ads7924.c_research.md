# Research: sources/bpf-next/drivers/iio/adc/ti-ads7924.c

Source group: `group-001937-53209c6620f2`
Grouped report: `Docs/researches/groups/group-001937-53209c6620f2_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-ads7924.c`
- Purpose: I2C/regmap IIO driver for the 4-channel ADS7924, operating mainly in continuous auto-scan mode and serving direct reads from channel result registers.
- Important symbols/config: `ads7924_data` holds regmap, VREF regulator, optional reset GPIO, a serialization mutex, and a `conv_invalid` flag used to discard the first stale sample after re-entering conversion mode.
- Data/control flow: probe validates child channel `reg` entries, enables `vref`, resets the chip, switches through `AWAKE` into `AUTO_SCAN`, programs minimum acquisition and zero power-up delay, then registers a direct-mode IIO device; `ads7924_get_adc_result()` uses auto-increment regmap reads of the 16-bit data pair and shifts to 12-bit result.
- Dependencies/integration: depends on I2C regmap, `vref` regulator, optional reset GPIO, and firmware child nodes describing which channels are actually valid; no buffered mode or triggers are implemented.
- Risks: `ads7924_get_channels_config()` only validates child nodes and counts them, but the driver still exposes all four channels in IIO regardless of that count; hard reset timing is an “educated guess”; direct reads rely on the continuous scan engine already running.
- Study notes: the key quirk is the mandated mode transition through `AWAKE` before entering other conversion modes, plus the stale-first-sample handling via `conv_invalid`.
