# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_acp_eng_regs.h

Source group: `group-001000-052dec8fc41a`
Grouped report: `Docs/researches/groups/group-001000-052dec8fc41a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_acp_eng_regs.h`
- Purpose: auto-generated register offsets for Gaudi2 `ARC_FARM_ARC0_ACP_ENG`, apparently an ACP arbitration/queue engine attached to ARC0.
- Important symbols/config: large banks of `ACP_PI_REG_[0..63]`, `ACP_CI_REG_[0..63]`, `ACP_PR_REG_[0..63]`, `ACP_MK_REG_[0..63]`, followed by selected queue/weight/debug registers such as `ACP_SELECTED_QUEUE_ID`, grant weights/counters, debug priority counters, and `ACP_DBG_REG`.
- Dependencies: standalone generated register-address header.
- Integration role: low-level programming surface for ARC0’s ACP engine, likely queue arbitration or packet scheduling associated with ARC-managed accelerators.
- Risks: names expose functionality but not field meaning; indexed banks imply software must know register semantics from companion masks/docs; since only addresses are present, accidental off-by-one indexing in higher layers would be hard to detect.
- Study notes: the repeated 64-entry banks strongly suggest per-queue state arrays; later registers look like arbitration instrumentation.
