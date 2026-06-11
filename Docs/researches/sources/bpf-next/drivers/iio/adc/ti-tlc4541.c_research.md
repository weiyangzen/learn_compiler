# Research: sources/bpf-next/drivers/iio/adc/ti-tlc4541.c

Source group: `group-001937-53209c6620f2`
Grouped report: `Docs/researches/groups/group-001937-53209c6620f2_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-tlc4541.c`
- Purpose: SPI IIO driver for TLC3541/TLC4541 single-channel ADCs, with optional triggered buffering and chip-specific 14-bit vs 16-bit scan formats.
- Important symbols/config: chip variants differ only in channel table metadata (`realbits`, `shift`); `scan_single_msg` is a prebuilt 3-transfer message matching the device’s “24 clocks to start, then conversion delay, then data” requirement.
- Data/control flow: direct reads claim direct mode, run the fixed SPI message, extract/shift/mask the first received word, and report scale from `vref`; probe performs a one-byte reset write before wiring the message and triggered buffer.
- Dependencies/integration: SPI, `vref` regulator, IIO triggered buffer, no IRQ-specific device signaling beyond external triggers.
- Risks: probe ignores the return value of the initial reset `spi_write`; the configured delay is `3` nanoseconds in `scan_single_xfer[1]`, while the file comment says conversion takes `2.94us`, so the delay unit/value look suspicious in the visible code; buffer payload sizing includes padding/timestamp-oriented layout assumptions in `rx_buf[8]`.
- Study notes: the main thing to inspect further is whether the middle transfer delay is intentionally relying on controller overhead or is an actual unit bug.
