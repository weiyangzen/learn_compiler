# Research: sources/bpf-next/drivers/spi/spi-sh-hspi.c

Source group: `group-003309-ca3047f89a7a`
Grouped report: `Docs/researches/groups/group-003309-ca3047f89a7a_research.md`

## `sources/bpf-next/drivers/spi/spi-sh-hspi.c`

- Purpose: simple SuperH HSPI controller driver with synchronous per-message PIO transfers and hardware-managed CS.
- Important symbols/configuration: minimal register set (`SPCR`, `SPSR`, `SPSCR`, `SPTBR`, `SPRBR`), RX-full status bit `RXFL`, per-device state in `struct hspi_priv`.
- Core flow: `hspi_transfer_one_message()` iterates transfers, reprograms hardware when CS is (re)asserted, sends each byte via `SPTBR`, waits for receive-ready, collects RX, and toggles CS around transfers based on `cs_change`.
- Dependencies/integration: SPI core `transfer_one_message`, common clock for divider search, runtime PM enabled at probe but no explicit runtime-PM calls in transfer path.
- Integration role: very small driver for byte-oriented SPI mode 0..3, with speed selection done by brute-force search over encoded divider values in `hspi_hw_setup()`.
- Risks: only 8-bit word transfers are exposed; timeout loops are fixed and short; controller setup is recomputed on each CS boundary rather than cached; no DMA/interrupt path.
- Study notes: useful as a compact example of “search best divider then do byte-at-a-time PIO.” `SPSCR` bit 6 is used for CS control.
