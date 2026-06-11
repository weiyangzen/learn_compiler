# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc7_qm_regs.h

Source group: `group-001000-052dec8fc41a`
Grouped report: `Docs/researches/groups/group-001000-052dec8fc41a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc7_qm_regs.h`
- Purpose: auto-generated register address map for `TPC7_QM`, the queue manager attached to TPC7.
- Important symbols/config: global QMAN control/status (`GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_CFG`, secure/non-secure props); producer queue state for four PQs (`PQ_BASE`, `PQ_SIZE`, `PI`, `CI`, `CFG`, status); completion queues for five CQs (`CQ_CFG*`, pointers, sizes, control, status, IFIFO counters); command processor state (`CP_MSG_BASE*`, LDMA offsets, fences, barriers, current instruction, debug, AXUSER fields); arbitration (`ARB_*` weights, credits, offsets, error status); clock gating and rate limiting (`CGM_*`, `HBW/LBW_*`); indirect gateway APB and error capture registers.
- Dependencies: standalone address header; logically pairs with field-mask headers and queue-manager enable/error macros elsewhere.
- Integration role: defines the programmable submission/completion and arbitration surfaces for TPC7 work dispatch.
- Risks: many indexed register banks must match exact queue counts in driver logic; mixing TPC, DMA, MME, and NIC QMAN conventions would be easy because layouts are similar; auto-generated offsets should be treated as hardware contract.
- Study notes: four PQs and five CQs are visible in the register layout; CP fence/barrier and LDMA support show that the QMAN does more than ring-buffer dispatch.
