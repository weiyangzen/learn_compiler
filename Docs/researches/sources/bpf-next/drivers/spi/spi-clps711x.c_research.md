# Research: sources/bpf-next/drivers/spi/spi-clps711x.c

Source group: `group-003302-7ec63dcc1048`
Grouped report: `Docs/researches/groups/group-003302-7ec63dcc1048_research.md`

## `sources/bpf-next/drivers/spi/spi-clps711x.c`
- Purpose: simple interrupt-driven SPI bus driver for CLPS711X/EP7209 using a single SYNCIO register path and syscon-backed clock phase control.
- Important symbols/configuration: `struct spi_clps711x_data` holds SYNCIO MMIO, syscon, clock, and active transfer pointers; `spi_clps711x_prepare_message()` toggles `SYSCON3_ADCCKNSEN` based on `SPI_CPHA`; `spi_clps711x_transfer_one()` starts transfer by writing first byte plus frame-length bits; ISR shifts one byte per interrupt until completion.
- Dependencies: clock API, regmap/syscon, platform IRQ/resource mapping, SPI core.
- Integration role: very small host driver using GPIO descriptors for CS and relying on one-byte interrupt cadence.
- Risks: no explicit handling for modes beyond CPHA/CS_HIGH; per-transfer clock rate is set directly with no error check; transfer width is limited to 1..8 bits.
- Study notes: flow is straightforward: start first byte in `transfer_one()`, continue byte-by-byte in ISR, finalize on `len == 0`.
