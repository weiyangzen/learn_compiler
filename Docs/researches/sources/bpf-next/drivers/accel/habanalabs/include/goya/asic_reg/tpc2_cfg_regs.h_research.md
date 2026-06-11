# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc2_cfg_regs.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc2_cfg_regs.h`
Purpose: auto-generated MMIO addresses for the main `TPC2_CFG` block, structurally matching `TPC1_CFG` for TPC instance 2.

Important symbols/configuration: repeated kernel and QM tensor descriptor banks (`0..7`, `DIM_0..4`), kernel base/TID/SRF/config/message registers, runtime control (`TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`, cache base, interrupts), and MBIST registers all reappear with base addresses shifted into the `0xE86xxx` range.

Dependencies/integration role: address-only per-instance map for compute configuration and launch. Any code using it will need field masks from other generated headers.

Risks: same risks as `TPC1_CFG`: huge flattened descriptor space, high chance of tensor-index/dimension-index confusion, and no local semantic guidance for control register bits.

Study notes: this file confirms that TPC configuration blocks are replicated almost identically across engines. Differences in behavior should not be inferred from these headers alone.
