# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_non_tensor_start_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_non_tensor_start_regs.h`
Purpose: start section of the non-tensor descriptor.  
Important symbols/configuration: 64-bit `BRAINS` and `HEADER` pointers split into low/high words, plus `EUS_MASTER` and `EUS_SLAVE`.  
Dependencies/integration/risk/study notes: likely the bridge between high-level descriptor metadata and the execution/control pipeline. Study it alongside `non_tensor_end` to understand the full non-tensor descriptor footprint.
