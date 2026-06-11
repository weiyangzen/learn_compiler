# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_tensor_a_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_tensor_a_regs.h`
Purpose: tensor descriptor registers for tensor `A`.  
Important symbols/configuration: per-dimension `VALID_ELEMENTS_0..4`, `LOOP_STRIDE_0..4`, `ROI_SIZE_0..3`, `SPATIAL_STRIDES_0..3`, and `START_OFFSET_0..3`.  
Dependencies/integration/risk/study notes: this is the main shape/stride windowing block for one operand. Risk is dimensionality confusion since some arrays are length 5 and others length 4, implying a mixed descriptor model.
