# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_n_down_ch1_regs.h

Source group: `group-000989-cf41cb4efd4c`
Grouped report: `Docs/researches/groups/group-000989-cf41cb4efd4c_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_n_down_ch1_regs.h`
- Purpose: auto-generated register map for `DMA_IF_E_N_DOWN_CH1`, the sibling `RTR_CTRL` channel to `CH0`.
- Important symbols/configuration: symbol families match `CH0` almost exactly: permission selection, HBM/SRAM polynomial registers, scrambling/rate limiting, E2E enable and counter registers, non-linear SRAM/HBM mapping, security/privilege range tables for `AW`/`AR`, and `RGL_*` timing/token controls.
- Dependencies: same model as `CH0`: requires external MMIO helpers and field semantics from elsewhere.
- Integration role: second per-channel control surface for the same east-north DMA interface block, likely programmed in parallel with channel 0 but at a distinct base address window.
- Risks: near-duplicate of `CH0` with only address and symbol-prefix changes; accidental cross-channel use is a realistic maintenance hazard. The large indexed matrices amplify copy/paste errors.
- Study notes: compare this file against `dma_if_e_n_down_ch0_regs.h` structurally, not line-by-line. The main thing to remember is identical register families shifted into the `0x4E2xxx` address region.
