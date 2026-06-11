# Research: sources/bpf-next/drivers/spi/spi-npcm-pspi.c

Source group: `group-003306-d7e451aa03ed`
Grouped report: `Docs/researches/groups/group-003306-d7e451aa03ed_research.md`

## `sources/bpf-next/drivers/spi/spi-npcm-pspi.c`

- Purpose: Interrupt-driven peripheral SPI controller driver for NPCM SoCs, aimed at straightforward 8/16-bit transfers.
- Important symbols/configuration: `struct npcm_pspi` caches transfer parameters (`mode`, `bits_per_word`, `speed_hz`) to avoid redundant register programming; `NPCM_PSPI_CTL1` holds enable, mode, interrupt, and divider bits; even-length 8-bit transfers are promoted to 16-bit words.
- Dependencies: SPI core, clock API, reset control, MMIO/IRQ, DT matches for `nuvoton,npcm750-pspi` and `nuvoton,npcm845-pspi`.
- Integration role: probe maps registers, enables the clock, resets hardware, requests the IRQ, and registers a controller with `transfer_one` plus prepare/unprepare hardware hooks to toggle IRQ bits; transfers complete by interrupt and completion wait.
- Risks: no DMA or FIFO batching, so long transfers are fully interrupt-driven; RX path generates dummy writes to clock data in; transfer parameter caching means unexpected out-of-band register changes would not be noticed; timeout is fixed at 2s per transfer.
- Study notes: the driver is small enough to read linearly; the most important behavior is in `npcm_pspi_handler()`, which advances the transfer state machine one word at a time.
