# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_s_down_ch0_regs.h

Source group: `group-000989-cf41cb4efd4c`
Grouped report: `Docs/researches/groups/group-000989-cf41cb4efd4c_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_s_down_ch0_regs.h`
- Purpose: auto-generated register map for `DMA_IF_E_S_DOWN_CH0`, another `RTR_CTRL` block, but for east-south instead of east-north.
- Important symbols/configuration: same families as the east-north channel headers: permission selection, HBM/SRAM polynomial tables, scrambling and rate limiting, E2E enable/size/counter state, non-linear mapping controls, `AW`/`AR` security and privilege range windows, and `RGL_*` watchdog/token controls.
- Dependencies: pure constant definitions; depends on external register access and field decoding.
- Integration role: per-channel routing/protection configuration for the east-south DMA interface path, likely analogous to the north-side channel with a different hardware base.
- Risks: because structure matches the north-side header closely, wrong-header inclusion can look correct at compile time while programming a different hardware block; `AW` vs `AR` and `SEC` vs `PRIV` mixups remain a major hazard.
- Study notes: this is best understood as the south-side clone of `dma_if_e_n_down_ch0_regs.h`, relocated into the `0x4A1xxx` address space.
