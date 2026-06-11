# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic3_qm0_regs.h

Source group: `group-000993-f7563107bbca`
Grouped report: `Docs/researches/groups/group-000993-f7563107bbca_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic3_qm0_regs.h`
Purpose: auto-generated MMIO register map for the `NIC3_QM0` QMAN hardware block.

Important symbols/configuration: same visible structure as earlier files, now rooted at `0xDA0000`. The header exposes control/status for global behavior (`GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_*`), queue state (`PQ_*`, `CQ_*`), command processor messaging and synchronization (`CP_MSG_BASE*`, `CP_FENCE*`, `CP_BARRIER_CFG_*`, `CP_CURRENT_INST_*`), arbitration (`ARB_WRR_WEIGHT_*`, `ARB_MST_AVAIL_CRED_*`, `ARB_ERR_*`), and system-level side registers (`CGM_*`, `LOCAL_RANGE_*`, bandwidth limiters, `IND_GW_APB_*`).

Dependencies/integration role: this header is likely included where Gaudi NIC3 queue-manager registers are programmed or polled. It contributes hardware offsets only; actual semantics depend on surrounding driver code.

Risks/study notes: macro names encode some operational hints, but there are no field masks, so a reader cannot infer exact programming values from this file alone. The consistent block layout across NICs makes diffing base addresses useful: `NIC3_QM0` is the same schema translated into the `0xDAxxxx` region.
