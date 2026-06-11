# Research: sources/bpf-next/drivers/spi/spi-realtek-rtl.c

Source group: `group-003308-f7b5f83a18d3`
Grouped report: `Docs/researches/groups/group-003308-f7b5f83a18d3_research.md`

## `sources/bpf-next/drivers/spi/spi-realtek-rtl.c`
- Purpose: very small Realtek RTL SPI controller driver for half-duplex flash-style accesses over a minimal register set.
- Important symbols/configuration: `struct rtspi` only stores MMIO base. Hardware control is through `RTL_SPI_SFCR` for byte ordering, `RTL_SPI_SFCSR` for CS and transfer length, and `RTL_SPI_SFDR` for data. `init_hw()` forces big-endian byte ordering and permanently disables CS1.
- Transfer engine: `transfer_one()` supports either TX-only or RX-only half-duplex transfers. It moves data in 4-byte chunks with `send4()/rcv4()` and tails with byte operations `send1()/rcv1()`. `wait_ready()` spins on `RTL_SPI_SFCSR_RDY`.
- Integration role: registers a minimal `spi_controller` with `SPI_CONTROLLER_HALF_DUPLEX`, custom `set_cs`, and no DMA/IRQ path. DT match targets several RTL83xx/RTL839x compatible strings.
- Hardware assumptions: only CS0 is actively used; CS1 is disabled during init. The code explicitly manipulates big-endian ordering in both directions to match how the data register packs bytes.
- Risks/study notes: no word-size negotiation, no concurrency protection, and only simple half-duplex transfer patterns are supported. `transfer_one()` ignores full-duplex semantics completely, which matches the controller flag choice.
