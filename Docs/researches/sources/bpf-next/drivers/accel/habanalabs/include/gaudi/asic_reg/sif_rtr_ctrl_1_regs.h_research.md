# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_1_regs.h

Source group: `group-000995-1223cdf212cc`
Grouped report: `Docs/researches/groups/group-000995-1223cdf212cc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_1_regs.h`
Auto-generated register map for `SIF_RTR_CTRL_1`; contents mirror `SIF_RTR_CTRL_0` with a different base address range. Important symbols again cover permutation/polynomial programming, RL and timeout controls for HBM/PCI/SRAM, E2E instrumentation, non-linear mapping tables, AW/AR security/private ranges, hit status, and RGL tuning/counters. Dependencies and integration role are the same as the instance-0 header: this is a per-instance address table consumed by common router-control logic. Risks/study notes: because almost every symbol differs only by instance number and address prefix, review should focus on address progression consistency rather than individual names; automated generation is essential here.
