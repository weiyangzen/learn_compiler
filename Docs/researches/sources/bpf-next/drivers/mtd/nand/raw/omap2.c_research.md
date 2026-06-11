# Research: sources/bpf-next/drivers/mtd/nand/raw/omap2.c

Source group: `group-002342-118150e15904`
Grouped report: `Docs/researches/groups/group-002342-118150e15904_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/omap2.c`
- Purpose/integration: TI OMAP GPMC NAND glue driver combining transfer-engine selection (plain, prefetch, DMA, IRQ), multiple ECC schemes (SW Hamming, HW Hamming, BCH4/8/16 with SW or ELM correction), and an exec-op controller backend.
- Important symbols/deps: prefetch/DMA paths (`omap_prefetch_enable/reset()`, `omap_nand_dma_transfer()`, `omap_nand_irq()`), ECC core (`omap_enable_hwecc*()`, `omap_calculate_ecc*()`, `omap_correct_data()`, `omap_elm_correct_data()`), BCH page/subpage ops, DT parsing in `omap_get_dt_info()`, and attach-time policy in `omap_nand_attach_chip()`. Depends on GPMC register ops, DMAEngine, optional ready GPIO, optional ELM device, and SW BCH helpers.
- Risks/study notes: configuration is highly combinatorial and DT-driven (`ti,nand-ecc-opt`, `ti,nand-xfer-type`, `ti,elm-id`), so attach-time validation is critical. OOB layout differs between HW and SW-corrected schemes, one ECC byte may be reserved for ROM compatibility in BCH4/8 HW modes, and a single shared `omap_gpmc_controller` serializes use of the ECC engine across instances.
