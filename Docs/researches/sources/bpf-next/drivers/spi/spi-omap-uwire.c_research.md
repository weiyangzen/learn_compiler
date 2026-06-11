# Research: sources/bpf-next/drivers/spi/spi-omap-uwire.c

Source group: `group-003307-7df4d193bf6a`
Grouped report: `Docs/researches/groups/group-003307-7df4d193bf6a_research.md`

## `sources/bpf-next/drivers/spi/spi-omap-uwire.c`
- Purpose: legacy OMAP1 MicroWire master using `spi_bitbang` and direct register pokes into the uWire block.
- Important symbols/config: `struct uwire_spi`, per-device `struct uwire_state`, global `uwire_base`, CSR/SR register bit definitions, `uwire_chipselect()`, `uwire_txrx()`, and `uwire_setup_transfer()` clock-divider logic.
- Dependencies/integration: tied to old OMAP1 headers/muxing, fixed physical base `UWIRE_BASE_PHYS`, and a functional clock `fck`. Exposes half-duplex transfers with 1..16 bits-per-word.
- Risks: uses a global MMIO base instead of per-instance state, so it is not multi-instance friendly. Polling relies on `wait_uwire_csr_flag()` with long jiffy-based timeouts and printk on failure. Address/IRQ handling is explicitly marked FIXME and still uses hard-coded assumptions like `bus_num = 2`.
- Study notes: `uwire_txrx()` shows the protocol behavior best; `uwire_setup_transfer()` explains how OMAP-specific dividers and mode bits map to SPI core settings.
