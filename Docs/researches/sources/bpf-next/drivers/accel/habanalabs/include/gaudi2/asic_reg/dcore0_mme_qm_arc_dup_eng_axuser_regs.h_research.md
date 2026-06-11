# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_arc_dup_eng_axuser_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_arc_dup_eng_axuser_regs.h`
Purpose: AXUSER register map for the ARC duplicate engine.  
Important symbols/configuration: same attribute families as other AXUSER blocks: ASID, MMU bypass, ordering, snoop, QoS, reduction/atomic, overrides, and LB metadata.  
Dependencies/integration/risk/study notes: integrates with ARC duplicate-engine memory transactions rather than duplication policy itself. Because the layout is identical to other AXUSER headers, software can likely reuse helpers parameterized by base address.
