# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_cfg_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_cfg_regs.h`
`TPC6_CFG` is another generated TPC programming map with the same major regions: kernel tensor descriptors, kernel base/TID/SRF/config, execution/status registers, QM mirror descriptors, AXI user fields, and MBIST controls. Integration-wise it is the MMIO schema for programming TPC6 work and observing engine state. Risks/study notes: because there are many contiguous descriptor registers, off-by-one addressing bugs would be easy if code ever computes offsets instead of using these macros.
