# Research: sources/bpf-next/drivers/iio/adc/ti-ads124s08.c

Source group: `group-001936-4fbe2c521ed6`
Grouped report: `Docs/researches/groups/group-001936-4fbe2c521ed6_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-ads124s08.c`
- Purpose: SPI IIO driver for TI ADS124S06/ADS124S08 family, exposing raw voltage channels with direct and triggered-buffer acquisition.
- Important symbols/configuration: command/register constants for reset/start/stop/read; chip table distinguishes 6-channel vs 12-channel parts; `ads124s_write_reg()` programs `INPUT_MUX`; `ads124s_read()` issues `RDATA` with a two-transfer SPI sequence and returns a 24-bit big-endian conversion; optional reset GPIO is supported.
- Dependencies: SPI, optional reset GPIO, IIO triggered buffer.
- Integration role: straightforward family driver selected by SPI ID / OF compatible, with no scale/offset sysfs ABI yet and only raw sampling exported.
- Risks: channel scan type declares `realbits=32`/`storagebits=32` while hardware read path returns a 24-bit value without explicit sign extension or scaling; trigger handler does not lock around per-channel reconfiguration/read sequences; no wait for DRDY/EOC is visible, so successful reads assume the device/protocol timing is already satisfied by command sequencing.
- Study notes: this file is relatively incomplete compared with other ADC drivers. The main things to inspect are the SPI read transaction and the absence of scale/ready-state handling.
