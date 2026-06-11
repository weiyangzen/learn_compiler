# Research: sources/bpf-next/drivers/media/rc/ir-spi.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/ir-spi.c`
- Transmit-only IR LED driver that uses an SPI device as the waveform generator for rc-core raw TX.
- `ir_spi_tx()` converts pulse/space durations from microseconds into carrier-cycle counts, expands them into a `u16` sample stream, enables a regulator around `spi_sync_transfer()`, and returns `count` on success; carrier and duty cycle are configured by `ir_spi_set_tx_carrier()` and `ir_spi_set_duty_cycle()`.
- Depends on SPI, regulator, firmware properties (`led-active-low`, `duty-cycle`), and rc-core raw TX registration.
- Risk/study point: memory usage scales with total carrier cycles, not with the number of pulse/space segments, so long transmissions can allocate very large temporary buffers.
