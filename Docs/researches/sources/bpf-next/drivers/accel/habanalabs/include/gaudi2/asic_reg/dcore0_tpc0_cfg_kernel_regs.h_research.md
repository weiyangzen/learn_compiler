# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_kernel_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_kernel_regs.h`
- Purpose: register map for the TPC “non-tensor descriptor” portion of a kernel launch, holding code addressing, thread-index dimensions, kernel metadata, and scalar register file preload state.
- Important symbols: `KERNEL_BASE_ADDRESS_{LOW,HIGH}`, `TID_BASE_DIM_*`, `TID_SIZE_DIM_*`, `KERNEL_CONFIG`, `KERNEL_ID`, `POWER_LOOP`, `SRF_0..31`, `KERNEL_ID_INC`, and `TID_BASE_SIZE_HIGH_DIM_*`.
- Dependencies/integration: works with the main TPC config block and tensor descriptor blocks to fully describe a kernel dispatch; the `SRF_*` sequence is likely consumed as initial scalar state by the TPC execution pipeline.
- Risks/study notes: many values are split across low/high or base/size-high registers, so descriptor packing must match hardware bit layout exactly; only one descriptor instance is visible here, so arraying is external.
