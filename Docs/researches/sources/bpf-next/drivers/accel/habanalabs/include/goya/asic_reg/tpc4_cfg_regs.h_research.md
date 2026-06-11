# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_cfg_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_cfg_regs.h`
Large auto-generated config-space map for `TPC4_CFG` (`Prototype: TPC`), defining kernel descriptor layout: eight `KERNEL_TENSOR_n` descriptors with per-dimension size/stride/base-offset, kernel base/TID/SRF registers, execution/status/control registers, QM shadow tensor/kernel descriptors, AXI user fields, and MBIST controls. This header is central to programming a TPC workload descriptor and mirrors both execution-side (`KERNEL_*`) and queue-manager-side (`QM_*`) views. Risks/study notes: descriptor ABI is implicit in register ordering; typos like `ICACHE_BASE_ADDERESS` show names are generated artifacts and should not be “fixed” in code.
