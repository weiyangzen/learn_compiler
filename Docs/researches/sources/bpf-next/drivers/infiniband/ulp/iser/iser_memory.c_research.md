# Research: sources/bpf-next/drivers/infiniband/ulp/iser/iser_memory.c

Source group: `group-002012-97872f553aae`
Grouped report: `Docs/researches/groups/group-002012-97872f553aae_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/iser/iser_memory.c`
- Purpose: DMA mapping and memory-registration logic for iSER initiator data/protection buffers, including plain DMA-key use, fast registration, and T10-PI signature MR setup.
- Important symbols/configuration: `iser_dma_map_task_data()`, `iser_dma_unmap_task_data()`, `iser_reg_mem_fastreg()`, `iser_unreg_mem_fastreg()`, `iser_fast_reg_mr()`, `iser_reg_sig_mr()`, `iser_set_sig_attrs()`, `iser_set_prot_checks()`.
- Dependencies: consumes `iscsi_iser_task` buffer metadata, SCSI protection helpers (`scsi_get_prot_op`, `scsi_prot_sg_count`, `t10_pi_ref_tag`), and RDMA MR APIs (`ib_map_mr_sg`, `ib_map_mr_sg_pi`, `ib_check_mr_status`).
- Integration role: chooses between cheap single-SGE DMA-key exposure and explicit MR registration, populates `iser_mem_reg` fields used by send path, and returns fastreg descriptors to the connection pool on completion/cleanup.
- Risks and study notes: `iser_reg_desc_get_fr()` blindly removes the first pool entry; if the pool can be exhausted under error/retry pressure this will fail catastrophically. Signature MRs are special-cased because they must be checked before reuse; that subtlety explains why PI cleanup happens both on normal response checking and on unregistration.
