# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_qm_masks.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_qm_masks.h`
Very large bitfield header for `DCORE0_EDMA0_QM` (`QMAN`). It defines queue-manager global enable/stop/flush, error policy, AX cache/protection policy, producer queues (`PQ*`), completion queues (`CQ*` and ARC CQ), command processor (`CP*`), fence/barrier machinery, PQC queue/cache state, arbitration controls, ARC writeback and message paths, L2H filters, indirect APB gateway, rate limiters, and performance counters. Important symbols include `GLBL_CFG*`, `GLBL_ERR_*`, `CP_FENCE*`, `ARB_*`, `PQC_*`, `SEI_*`, and `PERF_CNT_CFG`. Dependencies are on the matching regs file and, indirectly, on the ARC AUX and AXUSER/QMAN CGM sub-blocks for surrounding behavior. Integration role is the main software-programmable contract for EDMA0 queue submission, completion, command processing, and arbitration. Risks are substantial: many replicated indexed registers, several near-duplicate error/status families (`GLBL_ERR_STS` vs `_4`, message enable mirrors), and mixed host/ARC queue paths in one namespace.
