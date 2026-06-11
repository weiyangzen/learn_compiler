# Research: sources/bpf-next/drivers/spi/spi-rzv2h-rspi.c

Source group: `group-003309-ca3047f89a7a`
Grouped report: `Docs/researches/groups/group-003309-ca3047f89a7a_research.md`

## `sources/bpf-next/drivers/spi/spi-rzv2h-rspi.c`

- Purpose: newer Renesas RSPI driver for RZ/V2H-family style hardware, supporting wider BPW range, dynamic clock-source selection, and DMA/PIO transfers.
- Important symbols/configuration: `struct rzv2h_rspi_info` per-compatible clock/fifo metadata, bitrate search helpers `rzv2h_rspi_find_rate_fixed()` / `_variable()`, runtime state in `struct rzv2h_rspi_priv`.
- Core flow: `rzv2h_rspi_prepare_message()` disables SPI, finds best clock parameters (`spr`, `brdv`, optional `pclk` vs `tclk` source), programs SPCR/SPCMD/FIFO thresholds, enables SPI; `rzv2h_rspi_transfer_one()` chooses DMA if mapping/channels allow, otherwise word-by-word PIO.
- Dependencies/integration: SPI core prepare/unprepare, DMAEngine SG, bulk clock acquisition, reset controls `presetn`/`tresetn`, OF match data providing chip-specific clock behavior.
- Integration role: this is a family-specific modernization compared with older `spi-rspi.c`, especially around dynamic parent-rate tuning and 4..32 bpw support.
- Risks: `RZV2H_RSPI_RX(readl, u8)` reads 32-bit and truncates to 8-bit, which is intentional-looking but worth verifying against bus semantics; DMA path disables RX IRQ globally around transfer; fallback depends on SPI core retrying when `transfer->error = SPI_TRANS_FAIL_NO_START`.
- Study notes: the most distinctive part is clock search. `rzv2h_rspi_setup_clock()` chooses between fixed and variable source clocks and stores the exact realized bitrate in `transfer->effective_speed_hz`.
