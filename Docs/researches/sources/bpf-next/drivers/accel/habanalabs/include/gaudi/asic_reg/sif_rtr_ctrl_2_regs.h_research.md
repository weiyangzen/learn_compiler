# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_2_regs.h

Source group: `group-000995-1223cdf212cc`
Grouped report: `Docs/researches/groups/group-000995-1223cdf212cc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_2_regs.h`
Auto-generated MMIO definitions for `SIF_RTR_CTRL_2`, another router-control instance with the same register schema. Important groups remain scrambling/polynomial tables, RL/E2E/non-linear mapping controls, extensive AW/AR range programming for secure/private access control, hit reporting, and RGL latency/token/watchdog support. Dependencies are unchanged: companion field logic and MMIO primitives outside this prompt. Integration role is enabling uniform multi-instance programming across SIF router blocks while preserving distinct base addresses. Risks/study notes: the dense repeated `LOW/HIGH`, `BASE/MASK`, `AW/AR`, and `_CNT/_WRAP` naming makes semantic mix-ups easy; code using this header should lean on helper abstractions and loops.
