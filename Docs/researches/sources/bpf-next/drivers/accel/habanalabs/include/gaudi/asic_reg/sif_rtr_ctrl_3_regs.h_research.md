# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_3_regs.h

Source group: `group-000995-1223cdf212cc`
Grouped report: `Docs/researches/groups/group-000995-1223cdf212cc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_3_regs.h`
Auto-generated register-offset header for `SIF_RTR_CTRL_3`, the fourth visible SIF router-control instance. It exposes the same functional clusters as the other SIF/NIF router files: permutation selection, HBM/SRAM polynomial tables, RL knobs, E2E counters and sizing, non-linear address translation tables, address-range security/private filters for reads and writes, hit registers, and RGL timing/token controls. Dependencies are the same shared driver infrastructure used to read/write router-control blocks. Integration role is finalizing the per-instance register namespace needed for a multi-router Gaudi fabric driver. Risks/study notes: compare this file by pattern, not line-by-line meaning; the repeated auto-generated layout strongly suggests callers should abstract “instance + register family” rather than hard-code individual macros.
