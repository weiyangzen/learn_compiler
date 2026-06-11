# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc1_cfg_regs.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc1_cfg_regs.h`
Purpose: auto-generated MMIO addresses for the main `TPC1_CFG` block, covering tensor descriptors, kernel launch state, TPC execution control, and test/config registers for TPC instance 1.

Important symbols/configuration: there are two large descriptor banks, `KERNEL_TENSOR_0..7_*` and `QM_TENSOR_0..7_*`, each with base address, padding, config, and five dimensions of size/stride/base-offset; kernel launch control includes `KERNEL_KERNEL_BASE_ADDRESS_{LOW,HIGH}`, `TID_BASE/SIZE_DIM_*`, `KERNEL_SRF_0..31`, `KERNEL_CONFIG`, and `SYNC_OBJECT_MESSAGE`; runtime control/status registers include `TBUF_BASE_ADDR_*`, `SEMAPHORE`, flags, `STATUS`, `TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`, instruction cache base, interrupt cause/mask, and `TSB_CONFIG`; MBIST registers finish the block.

Dependencies/integration role: this is a register map only; field meanings are not present here, so code needs a matching masks/header elsewhere to safely program individual bits. It is the central ABI-like definition for configuring one TPC engine’s compute payload and control state.

Risks: only raw addresses are provided, so all semantic knowledge must come from external masks/specs; the repeated tensor layout is easy to index incorrectly; kernel and QM descriptor banks are structurally similar but distinct, inviting mix-ups; full engine control registers (`TPC_EXECUTE`, `TPC_STALL`) are high impact.

Study notes: the register naming reveals the high-level launch model: program tensor descriptors, set thread-ID ranges and scalar registers, then drive execution via control/status registers. `QM_TENSOR_*` suggests a second descriptor view or queue-manager-fed path alongside direct kernel descriptors.
