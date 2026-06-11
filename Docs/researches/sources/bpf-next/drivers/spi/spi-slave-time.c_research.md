# Research: sources/bpf-next/drivers/spi/spi-slave-time.c

Source group: `group-003310-9cfcc752a6c0`
Grouped report: `Docs/researches/groups/group-003310-9cfcc752a6c0_research.md`

## `sources/bpf-next/drivers/spi/spi-slave-time.c`
- Purpose: SPI target handler that returns the timestamp captured just before queuing the next async transfer, effectively reporting “time of previous message.”
- Important symbols: `struct spi_slave_time_priv` keeps a two-word big-endian transmit buffer; `spi_slave_time_submit()` fills `buf[0]` with seconds and `buf[1]` with microseconds using `local_clock()` and `do_div()`.
- Dependencies/config: uses SPI target async API, `local_clock()`, endian helpers, and a single persistent TX transfer.
- Integration role: continuously rearms a transmit-only target transfer so an external SPI master can sample host uptime without extra protocol framing.
- Risks/study notes: `local_clock()` is converted into 32-bit seconds plus 32-bit microseconds, so seconds truncate on long uptimes; data describes the previous submit time, not exact response-completion time.
