# Research: sources/bpf-next/include/linux/mtd/nand-qpic-common.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/nand-qpic-common.h`
- Purpose: shared register definitions, DMA transaction structures, and helper prototypes for Qualcomm QPIC/EBI2 NAND controllers.
- Key symbols: extensive register offsets/bitfields, controller limits (`NANDC_STEP_SIZE`, `MAX_NUM_STEPS`), DMA/BAM flags, `struct bam_transaction`, `struct desc_info`, `struct nandc_regs`, `struct qcom_nand_controller`, `struct qcom_nandc_props`, DMA prep/submission APIs.
- Dependencies/integration: low-level controller drivers use this as their hardware/DMA contract. Risk/study notes: register images are stored as contiguous little-endian DMA-able structs, many helpers depend on BAM vs ADM mode, and codeword/step terminology is hardware-defined here.
