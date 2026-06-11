# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cmdq_masks.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cmdq_masks.h`
Purpose: auto-generated bitfield definitions for the Goya `TPC0_CMDQ` block. It describes how software should pack/unpack control, status, queue, DMA, and fence-related MMIO registers.

Important symbols/configuration: `TPC0_CMDQ_GLBL_CFG0/1_*` gate PQF/CQF/CP/DMA enable, stop, and flush behavior; `*_GLBL_PROT_*` and `*_GLBL_ERR_CFG_*` define protection and stop-on-error policy; `CQ_*` fields describe completion queue pointer/size/control and rate limiting; `CP_MSG_BASE*`, `CP_LDMA_*`, `CP_FENCE*`, and `CP_STS_*` expose command processor messaging, local DMA offsets, fence counters, and execution readiness.

Dependencies/integration role: meant to pair with the register-address header for this same block and be consumed by low-level MMIO code that writes `mmTPC0_CMDQ_*` registers. The naming convention is stable and machine-generated, which is important for ABI-like register programming.

Risks: no type safety or helper macros, so callers must shift/mask correctly; many fields are full-width `0xFFFFFFFF`, making accidental raw writes easy; protection/error bits can materially change fault handling; queue and LDMA programming errors would be hard to debug without matching status register reads.

Study notes: this header shows the command queue micro-architecture clearly: global control -> CQ state -> CP message/LDMA/fence state. `CP_CURRENT_INST_{LO,HI}` and `GLBL_STS1` are useful landmarks when tracing command execution failures.
