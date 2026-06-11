# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_masks.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_masks.h`
- Purpose: bitfield definitions for the top-level `DCORE0_TPC0_CFG` register block.
- Important symbols: masks cover clocking and stalls (`CLK_EN`, `STALL_ON_ERR`), rate limiting, cache/TSB/MTRR settings, rounding/FP mode, AXI protections, execution commands (`TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`), interrupt state, opcode execution packing, and status/perf counters.
- Dependencies/integration: directly pairs with `dcore0_tpc0_cfg_regs.h`; low-level code uses the register addresses from that file and these shift/mask constants to compose or decode fields.
- Risks/study notes: generated masks are mechanically correct-looking but provide no type safety and no reset/default semantics; indexed registers such as `CGU_CPE_*`, locks, MTRRs, and LUT bases require external bookkeeping to avoid writing the wrong slot.
