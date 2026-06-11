# Research: sources/bpf-next/drivers/spi/spi-coldfire-qspi.c

Source group: `group-003302-7ec63dcc1048`
Grouped report: `Docs/researches/groups/group-003302-7ec63dcc1048_research.md`

## `sources/bpf-next/drivers/spi/spi-coldfire-qspi.c`
- Purpose: ColdFire queued-SPI host driver with external chip-select control callbacks, 8/16-bit queued transfers, interrupt wakeups, and runtime/system PM.
- Important symbols/configuration: `struct mcfqspi` contains MMIO, IRQ, clock, and board-provided `mcfqspi_cs_control`; `mcfqspi_transfer_msg8()` and `_msg16()` implement the queue-buffer programming model; `mcfqspi_transfer_one()` sets `QMR` based on mode/speed and dispatches by word size.
- Dependencies: platform data is mandatory (`mcfqspi_platform_data` and CS-control ops), MMIO/IRQ/clock APIs, runtime PM.
- Integration role: standard SPI controller with custom board-owned CS sequencing rather than generic GPIO/native CS logic.
- Risks: probe hard-depends on platform data, so no DT-native configuration here; transfer code uses wait queues on hardware-cleared `SPE` with no explicit timeout; 16-bit path assumes even transfer lengths.
- Study notes: the queued hardware model matters: command RAM, TX RAM, RX RAM, and queue wrap (`QWR`) are manually staged in chunks of 8/16 entries.
