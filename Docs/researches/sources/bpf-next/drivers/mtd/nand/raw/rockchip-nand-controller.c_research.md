# Research: sources/bpf-next/drivers/mtd/nand/raw/rockchip-nand-controller.c

Source group: `group-002343-d97f6f6def63`
Grouped report: `Docs/researches/groups/group-002343-d97f6f6def63_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/rockchip-nand-controller.c`
- Purpose: Rockchip NAND controller driver with versioned controller configs, DMA-based host BCH ECC, raw/`exec_op` support, and special boot-ROM OOB remapping for boot media.
- Important symbols: `struct nfc_cfg` captures SoC register layout and ECC status decoding; `rk_nfc_select_chip()` switches CE/timing/ECC per target; `rk_nfc_write_page_hwecc()` / `read_page_hwecc()` implement DMA transfers and boot-block ECC swapping; `rk_nfc_ooblayout_*()` exposes the MTD-visible metadata/ECC split.
- Dependencies/integration: bound by compatible-specific `nfc_cfg` tables (`px30`, `rk2928`, `rv1108`), requires `ahb` clock and optionally `nfc` clock plus IRQ, scans DT child chips with mandatory labels, and defaults chips to host-ECC mode.
- Risks/study notes: the boot-ROM layout remaps the first 4 OOB bytes, so physical spare layout and `chip->oob_poi` are intentionally different; `rk_nfc_write_page_raw()` prepares `nfc->page_buf` when `buf == NULL` but then writes from `buf`, which is a clear visible bug-risk; ECC failures mostly surface through `mtd->ecc_stats.failed` while the read path can still return success, so callers must respect stats rather than return value alone.
