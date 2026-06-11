# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_0_regs.h

Source group: `group-000995-1223cdf212cc`
Grouped report: `Docs/researches/groups/group-000995-1223cdf212cc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_0_regs.h`
Auto-generated MMIO address header for `SIF_RTR_CTRL_0`, structurally matching the NIF router-control block but for SIF instance 0. Important families are the same: permutation/scrambling and polynomial tables, HBM/PCI/SRAM rate limiting and timeouts, E2E transfer size/counter instrumentation, non-linear bank/offset selection, security/private AW and AR range windows, range-hit status, and RGL latency/token/bank watchdog controls. Dependencies are external MMIO accessors and any companion mask definitions; this file itself only names offsets. Integration role is to program one specific SIF router instance, probably in code shared with the other `sif_rtr_ctrl_*` headers via indexed instance selection. Risks/study notes: same structural hazards as NIF apply, and instance-local base differences mean mixing headers across instances would quietly target the wrong hardware.
