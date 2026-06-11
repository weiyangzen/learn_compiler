# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/goya_masks.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/goya_masks.h`
Handwritten convenience mask header layered on top of the generated register/mask headers. It collects frequently used multi-bit control masks for DMA/MME/TPC queue managers and reset flows, plus interrupt-field extraction masks and a few cross-instance aliases.

Important symbols include `QMAN_DMA_ENABLE`, `QMAN_DMA_FULLY_TRUSTED`, `QMAN_DMA_STOP`, `QMAN_DMA_ERR_MSG_EN`, the analogous MME/TPC macros, reset macros like `DMA_MME_TPC_RESET` and `RESET_ALL`, idle masks, and explicit aliases such as `DMA_QM_1_GLBL_CFG1_DMA_STOP_SHIFT`. Dependency is explicit: it includes `goya_regs.h`, then references many shift/mask macros from generated headers. Integration role is high-value: this is the bridge from raw field definitions to reusable driver policy constants. Risks: many macros hardcode QM0/TPC0/MME canonical field names, so they assume register-layout uniformity across replicated blocks; operator precedence in reset macros relies on C macro expansion and should be reviewed carefully before reuse in more complex expressions. Study note: this is the best file in the subset for understanding what the driver authors considered common control sequences.
