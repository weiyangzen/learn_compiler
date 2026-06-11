# Research: sources/bpf-next/drivers/mtd/nand/raw/gpmi-nand/gpmi-nand.c

Source group: `group-002338-db2192affa78`
Grouped report: `Docs/researches/groups/group-002338-db2192affa78_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/gpmi-nand/gpmi-nand.c`
- Purpose: full-featured i.MX/Freescale GPMI NAND controller driver with BCH ECC, DMA-driven operation chaining, boot-ROM bad-block handling, dynamic geometry selection, and runtime PM.
- Important symbols/config: `struct gpmi_nand_data` state is defined in the companion header; per-SoC `gpmi_devdata_*` tables capture clock sets, max BCH strength, EDO support, and reset quirks; `gpmi_nand_controller_ops` wires `attach_chip`, `setup_interface`, and `exec_op`.
- Core logic: `gpmi_nfc_exec_op()` converts generic NAND operations into chained MXS DMA PIO/data descriptors, optionally with BCH encode/decode; geometry is derived by `legacy_set_geometry()`, `set_geometry_by_ecc_info()`, or `set_geometry_for_large_oob()`; ECC read/write/raw paths handle inline ECC layout and bad-block-marker swapping/transcription.
- Integration role: probe acquires registers/IRQ/DMA/clocks, initializes/reset GPMI+BCH, scans NAND, creates BBT, and registers MTD; suspend/resume reinitialize blocks and mark timings dirty for reapply.
- Dependencies: MXS DMA engine, runtime PM, pinctrl PM, platform resources named `gpmi-nand`/`bch`, BCH/GPMI register headers, NAND core raw/ECC/BBT helpers, OF match data for SoC quirks.
- Risks/study notes: highly stateful path with shared DMA buffering and only one data instruction supported per op; BCH geometry/block-mark logic is the hardest area to study and is central to correctness; MX23 boot transcription and reset errata handling materially change behavior; subpage read is only enabled on certain SoCs and byte-aligned ECC parity.
