# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_s_down_ch1_regs.h

Source group: `group-000989-cf41cb4efd4c`
Grouped report: `Docs/researches/groups/group-000989-cf41cb4efd4c_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_s_down_ch1_regs.h`
- Purpose: auto-generated register map for `DMA_IF_E_S_DOWN_CH1`, the second east-south routing/control channel.
- Important symbols/configuration: identical conceptual groups to `CH0`: `PERM_SEL`, polynomial tables, `SCRAM_*`, `RL_*`, `E2E_*`, non-linear mapping (`NL_*`), `RANGE_*` security/privilege filters for write/read address channels, and `RGL_*` latency/token/watchdog registers.
- Dependencies: intended for inclusion by low-level driver code that already knows how to interpret these register groups.
- Integration role: channel-1 control plane for the east-south DMA path; likely one of the hardware programming surfaces used when bringing up or validating DMA routing and protection.
- Risks: same as the other channel headers, with especially high confusion potential versus `E_S_DOWN_CH0` and `E_N_DOWN_CH1` because naming differs by only one axis.
- Study notes: this file is structurally identical to the other `down_ch1` header, with addresses moved into `0x4A2xxx`. Treat it as a replicated register bank, not an independent design.
