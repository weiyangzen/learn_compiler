# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_tensor_b_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_tensor_b_regs.h`
Purpose: tensor descriptor registers for tensor `B`, mirroring tensor `A`.  
Important symbols/configuration: same families of `VALID_ELEMENTS`, `LOOP_STRIDE`, `ROI_SIZE`, `SPATIAL_STRIDES`, and `START_OFFSET`, at the next address range.  
Dependencies/integration/risk/study notes: integrates symmetrically with tensor `A`, so code should usually parameterize over the tensor prefix. Risk is assuming the two operands are interchangeable without checking operation-specific semantics elsewhere.
