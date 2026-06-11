# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_regs.h`
- Purpose: full address map for the main `DCORE0_TPC0_CFG` control block.
- Important symbols: broad coverage includes identity/config (`TPC_COUNT`, `TPC_ID`), gating and rate limit, TSB/MTRR tables, cache/LUT/protection registers, execution controls (`TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`), interrupt/status registers, and perf counters.
- Dependencies/integration: this is the central MMIO surface for TPC0 control and pairs directly with `dcore0_tpc0_cfg_masks.h`; subordinate descriptor/AXUSER/special blocks nearby complete the programming model.
- Risks/study notes: several commands are side-effectful and likely write-one-trigger; many indexed registers encode arrays as numbered macros, so loop bounds must come from hardware knowledge, not filename assumptions.
