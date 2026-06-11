# Research: sources/bpf-next/drivers/mtd/nand/ecc-mtk.c

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/nand/ecc-mtk.c`
- Purpose: MediaTek NAND ECC controller driver and public helper API used by NAND host drivers.
- Important symbols/config: `struct mtk_ecc_caps` captures SoC differences: supported strengths, register layout, error bitfield format, parity bits, and per-page IRQ behavior. Exported APIs include `of_mtk_ecc_get()`, `mtk_ecc_enable()`, `mtk_ecc_disable()`, `mtk_ecc_wait_done()`, `mtk_ecc_encode()`, `mtk_ecc_get_stats()`, `mtk_ecc_adjust_strength()`, and `mtk_ecc_get_parity_bits()`. DT compatibles cover `mt2701`, `mt2712`, `mt7622`, `mt7986`.
- Dependencies/integration: platform driver with MMIO, IRQ, DMA mapping, and clock management. Intended to be referenced via the `nand-ecc-engine` phandle by MediaTek NAND controllers.
- Risks: `mtk_ecc_get()` calls `clk_prepare_enable()` without checking its return value before reinitializing hardware. Locking is lifecycle-sensitive: `mtk_ecc_enable()` takes `ecc->lock`, and callers must reliably pair it with `mtk_ecc_disable()`.
- Study notes: encode/decode setup is register-driven, not request-driven at the MTD layer. The driver exposes a reusable engine primitive rather than a full NAND controller.
