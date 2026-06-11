# Research: sources/bpf-next/drivers/spi/spi-mtk-snfi.c

Source group: `group-003306-d7e451aa03ed`
Grouped report: `Docs/researches/groups/group-003306-d7e451aa03ed_research.md`

## `sources/bpf-next/drivers/spi/spi-mtk-snfi.c`

- Purpose: SPI-NAND controller driver layered on MediaTek NFI/SNFI hardware, translating between controller-interleaved page/FDM layout and Linux SPI-NAND page/OOB expectations, with integrated ECC-engine support.
- Important symbols/configuration: `struct mtk_snand_caps` captures sector/FDM/fifo geometry and bad-block-mark behavior; `struct mtk_snand_conf` stores current page format; `autofmt`, `bbm_swap`, and `empty_page_check` drive layout handling; `mtk_snand_mem_caps` advertises ECC-aware SPI-MEM support.
- Dependencies: SPI-MEM, NAND core, MediaTek NAND ECC engine (`of_mtk_ecc_get()`, `mtk_ecc_*`), DMA mapping, IRQ completion, DT-compatible SoC caps (`mt7622`, `mt7629`, `mt7986`).
- Integration role: registers both a SPI controller and a host hardware ECC engine; page-cache-like SPI-MEM ops go through `mtk_snand_read_page_cache()`/`mtk_snand_write_page_cache()`, while simpler commands fall back to SNFI MAC GPRAM transactions via `mtk_snand_mac_io()`.
- Risks: ECC parity bytes are intentionally inaccessible; correctness depends on the SPI-NAND core calling `prepare_io_req()`/`finish_io_req()` around page ops so `autofmt` and ECC config are set; BBM swapping for newer SoCs is subtle and BootROM-driven; supported page/oob sizes are constrained by hardcoded spare-size tables.
- Study notes: the large opening comment is essential; it explains why the driver has to de-interleave DMA data, mirror FDM into synthetic OOB, and swap bad-block markers.
