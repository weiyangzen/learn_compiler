# Research: sources/bpf-next/drivers/spi/spi-mt7621.c

Source group: `group-003306-d7e451aa03ed`
Grouped report: `Docs/researches/groups/group-003306-d7e451aa03ed_research.md`

## `sources/bpf-next/drivers/spi/spi-mt7621.c`

- Purpose: MT7621 SPI controller driver for basic half-duplex transfers, optimized around flash-style command/read/write sequences.
- Important symbols/configuration: `struct mt7621_spi` keeps controller base, system clock, chosen speed, and `pending_write`; `MASTER_MORE_BUFMODE` and `MASTER_FULL_DUPLEX` reflect the hardware’s buffered/half-duplex model; native CS count is fixed at 2.
- Dependencies: SPI core, DT matching (`ralink,mt7621-spi`), enabled system clock, device reset API, memory-mapped register access.
- Integration role: probe sets up a half-duplex `spi_controller` with native CS handling; `prepare_message()` scans transfers to select the slowest speed, and `transfer_one()` dispatches to `mt7621_spi_read_half_duplex()` or `mt7621_spi_write_half_duplex()`.
- Risks: full-duplex is explicitly rejected because silicon behavior is unreliable; comments state only SPI mode 0 is trustworthy; command/data packing is byte-order sensitive (`swab32()` around opcode/data registers); controller buffer handling is small and stateful through `pending_write`.
- Study notes: the key quirk is that “opcode” and subsequent payload bytes share a small register window, so reads/writes are really custom half-duplex transactions rather than general SPI streaming.
