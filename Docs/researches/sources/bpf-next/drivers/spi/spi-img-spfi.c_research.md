# Research: sources/bpf-next/drivers/spi/spi-img-spfi.c

Source group: `group-003304-40be8ad5162d`
Grouped report: `Docs/researches/groups/group-003304-40be8ad5162d_research.md`

## `sources/bpf-next/drivers/spi/spi-img-spfi.c`
- Purpose: Imagination SPFI controller driver supporting PIO and DMA SPI transfers, including dual/quad modes.
- Important symbols/config: `struct img_spfi` stores clocks, MMIO/phys base, DMA channels, and DMA-busy flags. `img_spfi_config()` sets per-CS bit clock divisor, transfer size, DMA enable bits, and transfer mode; `img_spfi_start_pio()` polls FIFO status/data registers; `img_spfi_start_dma()` configures slave DMA against 8-bit or 32-bit FIFOs; `spfi_wait_all_done()` gates completion.
- Dependencies/integration: depends on clocks (`sys`, `spfi`), DMAEngine, runtime/system PM, optional DT property `img,supports-quad-mode`, and optional `spfi-max-frequency`.
- Risks: DMA completion callbacks call `spfi_wait_all_done()` themselves, so hardware completion semantics matter; DMA fallback is all-or-nothing at probe time; transfer size is limited by `SPFI_TRANSACTION_TSIZE_MASK`; only 8-bit and 32-bit BPW are advertised.
- Study notes: notable for separate 8-bit vs 32-bit FIFO paths and for enabling only error IRQs while polling normal FIFO progress in PIO.
