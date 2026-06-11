# Research: sources/bpf-next/drivers/spi/spi-pxa2xx.c

Source group: `group-003308-f7b5f83a18d3`
Grouped report: `Docs/researches/groups/group-003308-f7b5f83a18d3_research.md`

## `sources/bpf-next/drivers/spi/spi-pxa2xx.c`
- Purpose: main reusable PXA2xx/CE4100/Quark/LPSS/MRFLD/MMP2 SPI controller implementation. It owns transfer orchestration, IRQ/PIO logic, DMA handoff, chip configuration, chip select behavior, LPSS private registers, and PM.
- Important symbols/configuration: `struct chip_data` caches per-slave `cr1`, Quark `dds_rate`, generic threshold bits, and LPSS threshold encodings. `lpss_platforms[]` describes private-register offsets/thresholds/quirks per LPSS family. Several helper predicates (`is_lpss_ssp`, `is_quark_x1000_ssp`, etc.) drive variant-specific register programming.
- Transfer engine: `pxa2xx_spi_transfer_one()` flushes FIFOs, selects typed read/write handlers (`u8/u16/u32` or null), computes clock divisors, chooses DMA if the core already mapped the transfer, programs thresholds and control registers, restarts SSP, and enables IRQ/service bits. IRQ servicing lives in `ssp_int()` and `interrupt_transfer()`, which handle FIFO service, RX timeout, overrun/underrun, dynamic threshold changes, and completion.
- Clocking/variant logic: `quark_x1000_get_clk_div()` is a specialized divisor search using Quark DDS and SCR rules; other variants use `ssp_get_clk_div()`. `pxa2xx_configure_sscr0()` and `pxa2xx_spi_get_ssrc1_change_mask()` abstract major register-layout differences between classic PXA, CE4100, and Quark.
- Chip select / LPSS integration: `pxa2xx_spi_set_cs()` routes to `cs_assert/cs_deassert`; LPSS uses software CS via private registers and may temporarily force clock ungating to make CS edges visible (`cs_clk_stays_gated` quirk). CE4100 uses `SSSR` alternate frame bits for CS selection.
- Probe/remove and PM: `pxa2xx_spi_probe()` allocates `spi_controller`, requests IRQ, optionally sets up DMA, enables the SSP clock, writes default register state, performs LPSS private setup, optionally acquires a target `ready` GPIO, and registers the controller. Suspend/resume coordinate SPI core suspension with clock/runtime PM.
- Risks/study notes: this file packs a lot of SoC-specific behavior behind shared abstractions. Error handling is subtle: `handle_err`, DMA overrun completion, and `atomic_t dma_running` interact across files. LPSS private-register handling and target-mode support are easy to miss if only looking at the generic PIO path.
