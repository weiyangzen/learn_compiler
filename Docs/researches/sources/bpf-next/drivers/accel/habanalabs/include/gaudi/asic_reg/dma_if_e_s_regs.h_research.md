# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_s_regs.h

Source group: `group-000989-cf41cb4efd4c`
Grouped report: `Docs/researches/groups/group-000989-cf41cb4efd4c_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_s_regs.h`
- Purpose: auto-generated top-level register map for `DMA_IF_E_S`, the east-south parent `DMA_IF` block.
- Important symbols/configuration: global HBM credit counters/limiters, `SOB`/`DMA0`/`DMA1` protection and privilege min/max windows, hit-report registers, bin-selection registers, `SOB_CG_EN`, and HBM I2C/misc controls.
- Dependencies: same pattern as `dma_if_e_n_regs.h`; this is address metadata only, not executable logic.
- Integration role: parent block configuration/diagnostic surface for the east-south DMA interface, complementing the per-channel router-control headers.
- Risks: broad register repetition makes semantic mistakes easy, especially when switching between `E_N` and `E_S` blocks; because these are hardware ABI constants, any generator/spec drift would have system-wide impact.
- Study notes: this file mirrors `dma_if_e_n_regs.h` almost exactly, but with a south-side base (`0x4Axxxx`). For study, map the repeated pattern once, then track only the block prefix and address-space shift.
