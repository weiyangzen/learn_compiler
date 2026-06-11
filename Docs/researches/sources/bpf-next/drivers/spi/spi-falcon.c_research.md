# Research: sources/bpf-next/drivers/spi/spi-falcon.c

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-falcon.c`
- Purpose: Lantiq Falcon serial-flash SPI controller driver specialized around flash command/address/dummy/data phases rather than generic full-duplex SPI.
- Important symbols: `falcon_sflash_xfer()` is a state machine over `BEGIN`/`END`, opcode, address, dummy, read, and write phases; `priv->sfcmd` caches command state across transfers in one SPI message.
- Dependencies: Lantiq SoC EBU register helpers (`ltq_ebu_*`, `ltq_sys1_w32_mask`), SPI message iteration, OF platform driver framework.
- Integration role: registers as a half-duplex SPI controller and translates SPI message sequences into serial-flash register operations.
- Risks: logic assumes upper layers structure transfers in flash-like phases; dummy bytes are recognized only if they are zero. Read path busy-waits on `SFSTAT_CMD_PEND` and errors on `SFSTAT_CMD_ERR`.
- Study notes: `transfer_one_message` is the primary abstraction here; there is no IRQ/DMA path. CS persistence is implemented via `SFCMD_KEEP_CS_KEEP_SELECTED` across transfer segments.
