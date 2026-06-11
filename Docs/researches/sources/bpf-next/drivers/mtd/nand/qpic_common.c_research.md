# Research: sources/bpf-next/drivers/mtd/nand/qpic_common.c

Source group: `group-002335-7cf115d4b8ac`
Grouped report: `Docs/researches/groups/group-002335-7cf115d4b8ac_research.md`

## `sources/bpf-next/drivers/mtd/nand/qpic_common.c`
- Shared Qualcomm QPIC DMA/BAM infrastructure: allocates controller-side buffers/state, builds BAM or ADM DMA descriptors for register/data traffic, submits descriptor chains, and tears them down. This is controller-common plumbing, not chip protocol logic.
- Important symbols/config: `qcom_nandc_alloc()/unalloc()`, `qcom_alloc_bam_transaction()`, `qcom_prepare_bam_async_desc()`, `qcom_prep_{bam,adm}_dma_desc*()`, `qcom_{read,write}_{reg,data}_dma()`, `qcom_submit_descs()`, `struct bam_transaction`, `struct desc_info`, and `supports_bam` branching from `nandc->props`.
- Risks/study notes: BAM bookkeeping is position-driven and easy to desynchronize; descriptor ownership spans mapping, DMA submission, callback completion, and list cleanup, so partial-failure handling is the main thing to audit; `qcom_alloc_bam_transaction()` manually carves one allocation into several arrays, so any size math drift would be severe.
