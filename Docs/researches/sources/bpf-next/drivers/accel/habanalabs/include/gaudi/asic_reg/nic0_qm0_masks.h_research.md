# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic0_qm0_masks.h

Source group: `group-000992-94ae7341e77c`
Grouped report: `Docs/researches/groups/group-000992-94ae7341e77c_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic0_qm0_masks.h`
- Auto-generated bitfield definitions for `NIC0_QM0`; unlike the pure address headers, this file exposes actual register semantics for queue-manager configuration, status, arbitration, error handling, clock gating, AXI attributes, and indirect APB access.
- Important fields include global enable/stop/flush bits (`GLBL_CFG0/1`), protection and stop-on-error policy (`GLBL_PROT`, `GLBL_ERR_CFG`), ASID/MMBP attributes for secure and non-secure traffic, queue credit/inflight counters, CP fence/barrier/debug fields, and arbiter credit/fullness/error state.
- This header is the semantic companion to `nic0_qm0_regs.h`: consumers combine `mmNIC0_QM0_*` addresses with these `*_SHIFT`/`*_MASK` definitions to build register values and decode status.
- It also exposes subtle per-register variants, notably specialized `_4` forms for `GLBL_STS1` and `GLBL_MSG_EN`, so software cannot assume every indexed bank has identical bit allocation even when names are similar.
- Risks and study notes: many fields are full-width `VAL_MASK 0xFFFFFFFF`, so range checking must happen elsewhere; spec typos like `CHOISE` are part of the ABI naming and should not be “cleaned up” casually in generated/consuming code.
