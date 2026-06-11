# Research: sources/bpf-next/drivers/mtd/nand/raw/vf610_nfc.c

Source group: `group-002344-f741213cd329`
Grouped report: `Docs/researches/groups/group-002344-f741213cd329_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/vf610_nfc.c`
Freescale VF610/MPC5125-style NAND controller driver using internal SRAM buffers, exec-op for generic transactions, and page-level hardware ECC for specific 2K-page configurations.

- The controller exposes a sequenced command engine (`vf610_nfc_cmd`, `vf610_nfc_run`, `vf610_nfc_done`) driven by an op parser; data moves through internal SRAM windows (`NFC_MAIN_AREA`) instead of external DMA.
- Endianness handling is explicit and nuanced: SRAM stores big-endian words, so `vf610_nfc_rd_from_sram`/`vf610_nfc_wr_to_sram` optionally byte-swap depending on access style, with `data_access` used to suppress swapping for historical full-page paths.
- Hardware ECC support is narrow: `vf610_nfc_attach_chip` only accepts on-host ECC for 2K-page devices with large enough OOB, requires ECC step size equal to page size, truncates OOB to 64 bytes, and supports only 24-bit (`ECC_45_BYTE`) or 32-bit (`ECC_60_BYTE`) correction modes.
- Page read/write helpers (`vf610_nfc_read_page`, `vf610_nfc_write_page`) run full-page transfers through SRAM, then inspect ECC status stored back into SRAM (`ECC_SRAM_ADDR`) and use erased-page checks when the controller reports failure on likely-empty data.
- Risks: strong hardware assumptions (single 2K step, one chip, fixed SRAM limits, no DMA/pipeline use), nontrivial endian behavior that is easy to misread, and ECC/OOB handling is tailored to a very specific controller contract rather than generic NAND layouts.
