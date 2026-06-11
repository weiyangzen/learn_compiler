# Research: sources/bpf-next/drivers/mtd/nand/raw/mtk_nand.c

Source group: `group-002340-cb101b02f60e`
Grouped report: `Docs/researches/groups/group-002340-cb101b02f60e_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/mtk_nand.c`
- Purpose: MediaTek NFI controller driver with an external MTK ECC engine, DMA-based page/subpage access, hardware-managed FDM bytes, and SoC-specific spare-size capabilities.
- Important symbols/configuration: NFI register macros (`NFI_CNFG`, `NFI_PAGEFMT`, `NFI_CON`, `NFI_FDM*`), capability tables (`mtk_nfc_caps_*`), FDM/bad-mark metadata structs (`mtk_nfc_fdm`, `mtk_nfc_bad_mark_ctl`), and the controller scratch buffer `nfc->buffer` used to pack/unpack controller layout.
- Dependencies: raw NAND core, MediaTek ECC companion API (`of_mtk_ecc_get()`, `mtk_ecc_*()`), DMA mapping, clocks, IRQ completion, and DT child nodes for chip-select assignment.
- Integration role: attach chooses/adjusts ECC strength from NAND requirements, picks a supported spare-per-sector, derives FDM layout, installs read/write/subpage hooks, and uses `exec_op` only for generic byte/command/address sequences. Bulk page I/O goes through specialized DMA paths and the external ECC block.
- Risks: controller only supports 8-bit bus; bad-block marker handling is nontrivial because MTK stores per-sector FDM separately and may swap the BBM into data area (`mtk_nfc_bad_mark_swap`). OOB handling is partly synthetic: free bytes come from FDM registers while ECC parity occupies the trailing OOB region.
- Study notes: understand three representations: user-visible page/OOB, controller DMA buffer (`mtk_data_ptr()`/`mtk_oob_ptr()`), and FDM register view. `mtk_nfc_read_subpage()` and `mtk_nfc_write_page()` show the real integration with the external ECC engine and are the core of the driver.
