# Research: sources/bpf-next/drivers/mmc/host/tmio_mmc.h

Source group: `group-002327-d17ca3a8646d`
Grouped report: `Docs/researches/groups/group-002327-d17ca3a8646d_research.md`

## `sources/bpf-next/drivers/mmc/host/tmio_mmc.h`
- Purpose: shared TMIO/MMC register definitions, bit masks, host data structures, DMA-ops contract, exported core APIs, and access helpers for TMIO-family controller implementations.
- Important symbols/config: `struct tmio_mmc_host`, `struct tmio_mmc_dma_ops`, register offsets like `CTL_SD_CMD`, merged status/mask semantics (`CTL_STATUS`, `CTL_IRQ_MASK`), and flags such as `TMIO_MASK_IRQ`, `CARD_OPT_*`, `DMA_ENABLE_DMASDRW`.
- Dependencies/integration: consumed by `tmio_mmc_core.c` and wrapper drivers such as `uniphier-sd.c`; host embeds callback hooks (`set_clock`, `clk_enable`, `reset`, `check_retune`, DMA ops) so platform drivers supply SoC-specific behavior without duplicating the core.
- Risks/study notes: helper layer assumes register layout may be 16/32/64-bit via `bus_shift` and port-width flags; `sd_ctrl_write32_as_16_and_16()` special-cases IRQ/status writes with `sdcard_irq_setbit_mask`, so wrappers must understand those side effects; this header is ABI-like for all TMIO-derived drivers in-tree.
