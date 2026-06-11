# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_arc_dup_eng_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_arc_dup_eng_regs.h`
Purpose: register map for the ARC duplicate engine, which appears to replicate transactions across engine groups.  
Important symbols/configuration: destination address tables for TPC/MME/NIC/EDMA/PDMA/ROT/reserved engines, per-class masks, multiple `DUP_TRANS_DATA_Q_*_*` banks, general/breakpoint config, group address offsets, debug/status, and ARC context/CID tables.  
Dependencies/integration/risk/study notes: integrates with multi-engine broadcast or duplication routing inside the queue manager. Risk is configuration explosion: wrong masks, offsets, or context IDs could duplicate commands to the wrong engines.
