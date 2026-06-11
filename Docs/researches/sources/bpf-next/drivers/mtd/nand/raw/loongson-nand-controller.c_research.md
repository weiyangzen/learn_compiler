# Research: sources/bpf-next/drivers/mtd/nand/raw/loongson-nand-controller.c

Source group: `group-002339-715de8a425ee`
Grouped report: `Docs/researches/groups/group-002339-715de8a425ee_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/loongson-nand-controller.c`
- Purpose: Loongson NAND controller driver implementing the modern NAND op parser plus DMA-backed data transfers.
- Important symbols: `struct loongson_nand_op` is a parsed/controller-friendly representation of a NAND sub-operation; `struct loongson_nand_data` captures SoC-specific register semantics, timing defaults, DMA width, and address packing; `loongson_nand_op_parser` defines accepted op shapes for read-id, status, zero-length command sequences, and page data operations.
- Dependencies: uses regmap over controller MMIO, one DMA channel named `rxtx`, SoC match data for LS1B/LS1C/LS2K variants, and a single child NAND node. Some variants need extra DMA-routing setup via `ls2k1000_nand_apbdma_config()`.
- Integration role: bridges raw NAND’s `nand_operation` model to controller-native register programming and DMA execution; `attach_chip` programs cell-size/timing registers after identification.
- Risks: the driver only accepts a narrow command set/sequence set in `loongson_nand_check_op()`, so unsupported NAND op patterns will fail early. DMA path rejects unaligned subpage writes (`-EOPNOTSUPP`) and uses a bounce buffer only for reads. `dev_err()` for unsupported chip size prints `%u` with `mtd->writesize` but labels it as MB in the preceding field, which is only a logging mismatch.
- Study notes: strong example of `nand_op_parser_exec_op()` usage and of separating data-bearing subops from command-only/status/read-id cases.
