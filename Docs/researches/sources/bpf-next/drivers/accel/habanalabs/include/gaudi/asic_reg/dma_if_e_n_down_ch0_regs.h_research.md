# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_n_down_ch0_regs.h

Source group: `group-000989-cf41cb4efd4c`
Grouped report: `Docs/researches/groups/group-000989-cf41cb4efd4c_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_n_down_ch0_regs.h`
- Purpose: auto-generated register map for `DMA_IF_E_N_DOWN_CH0`, labeled `RTR_CTRL`; it appears to describe one east-north DMA interface “down” routing/control channel.
- Important symbols/configuration: `PERM_SEL`; HBM/SRAM polynomial tables (`HBM_POLY_H3_*`, `SRAM_POLY_H3_*`); scrambling and rate-limit controls (`SCRAM_*`, `RL_*`); end-to-end checking/counters (`E2E_*`); non-linear mapping selectors/banks/offsets (`NON_LIN_EN`, `NL_*`); security/privilege address-range filters for `AW` and `AR`; `RGL_*` latency/token/bank/watchdog controls.
- Dependencies: meant to be included by code that already knows the semantic meaning of each register field and can issue MMIO reads/writes.
- Integration role: per-channel routing/protection configuration for traffic going through this DMA interface slice, especially address-range enforcement and HBM/SRAM mapping behavior.
- Risks: dense replicated register windows (`BASE/MASK`, `LOW/HIGH`, `AW/AR`, `SEC/PRIV`) make off-by-one and wrong-dimension bugs likely; the hardware-facing naming implies consumers must preserve exact constants.
- Study notes: the file breaks down into policy tables, link/error-control knobs, address-remap tables, then large security/privilege range matrices. `CH0` base addresses are in the `0x4E1xxx` range.
