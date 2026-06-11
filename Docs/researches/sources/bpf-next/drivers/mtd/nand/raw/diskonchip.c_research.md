# Research: sources/bpf-next/drivers/mtd/nand/raw/diskonchip.c

Source group: `group-002338-db2192affa78`
Grouped report: `Docs/researches/groups/group-002338-db2192affa78_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/diskonchip.c`
- Purpose: legacy M-Systems DiskOnChip raw NAND driver for DoC 2000, Millennium, and Millennium Plus; bridges odd ASIC command/ECC/partition behavior into the generic NAND/MTD stack.
- Important symbols/config: `struct doc_priv` carries controller state, chip/floor selection, RS decoder, media-header pages, and a `late_init` hook; module params control probing, dword reads, autopartitioning, ECC failure suppression, and writable BBT behavior.
- Core logic: separate `exec_op` paths for DoC 2000/Millennium (`doc200x_exec_op`) and Millennium Plus (`doc2001plus_exec_op`); custom hardware ECC enable/calc/correct path uses `doc_ecc_decode()` plus lib/rslib Reed-Solomon decoding.
- Integration role: runs `nand_scan()`, then defers bad-block-table/media-header/partition setup through `nftl_scan_bbt()` or `inftl_scan_bbt()` based on detected model; exposes MTD partitions via `mtd_device_register()`.
- Dependencies: generic raw NAND core, MTD partition helpers, `doc2000.h` register macros, INFTL/NFTL header formats, RS library, MMIO helpers.
- Risks/study notes: probe is heuristic and writes controller reset state during detection; partition discovery mutates NAND/MTD erase geometry after `nand_scan()`; INFTL multi-floor support is explicitly unsupported; ECC/BBT/media-header handling is tightly tied to legacy on-flash layout assumptions.
