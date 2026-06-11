# Research: sources/bpf-next/drivers/mtd/nand/raw/marvell_nand.c

Source group: `group-002340-cb101b02f60e`
Grouped report: `Docs/researches/groups/group-002340-cb101b02f60e_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/marvell_nand.c`
- Purpose: full raw NAND controller driver for Marvell NFCv1/NFCv2 blocks, covering probe, DT/platform binding variants, timing setup, `exec_op`, DMA/PIO transfer paths, and hardware ECC handling for both Hamming and BCH.
- Important symbols/configuration: large register map/macros (`NDCR`, `NDSR`, `NDCB*`, `NDTR*`), controller/chip state structs (`marvell_nfc`, `marvell_nand_chip`, `marvell_nfc_caps`), and the hard-coded `marvell_nfc_layouts[]` table that maps page size + requested ECC step/strength to the controller’s nonstandard data/spare/ECC packing.
- Dependencies: Linux raw NAND core (`nand_scan`, `nand_op_parser_exec_op`, `nand_*_op()` helpers, OOB layout hooks), DMAengine for NFCv1, clocks, IRQ/completion, DT/syscon/regmap for SoCs that need system-controller enablement, and optional legacy `pxa3xx_nand_platform_data`.
- Integration role: bridges NAND core operations into controller-specific command-buffer programming. It supports two execution styles: parser-driven generic ops (`marvell_nfc_exec_op`) and optimized page/OOB read/write hooks selected during `marvell_nand_hw_ecc_controller_init()`. Attach time also fixes BBT/OOB behavior for layouts where BBM lands in data.
- Risks: behavior is highly layout-sensitive; BCH “strength” exposed to callers is translated to fixed 16-bit hardware correction with variable chunking, which is easy to misread. There are multiple controller quirks: 2 KiB max transfer chunk, raw “naked” continuation reads/writes, CS1/CS3 caveats, and special empty-page reread paths to suppress false ECC failures.
- Study notes: the main flow is `probe -> marvell_nfc_init -> marvell_nand_chips_init -> nand_scan`, then per-operation `select_target -> prepare_cmd/send_cmd/end_cmd`. For ECC study, compare `marvell_nfc_hw_ecc_hmg_*` vs `marvell_nfc_hw_ecc_bch_*`; they encode two very different page layouts and recovery strategies.
