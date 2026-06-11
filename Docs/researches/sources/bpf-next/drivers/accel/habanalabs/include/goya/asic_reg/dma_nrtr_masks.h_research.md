# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_nrtr_masks.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_nrtr_masks.h`
Bitfield definitions for the DMA network/router (`DMA_NRTR`, prototype `IF_NRTR`). It covers credit configuration, arbitration debug state, split-transaction tuning, range-hit/range-base/range-mask programming for HBW/LBW, regulator enable/result fields, and scramble toggles.

Important configuration points are `DMA_NRTR_HBW_MAX_CRED_*` / `LBW_MAX_CRED_*`, `DMA_NRTR_SPLIT_CFG_*` flags, per-direction saturation/reset-timeout fields, and the range-hit/mask/base encodings. Dependencies are the corresponding registers in `dma_nrtr_regs.h`; `goya_regs.h` pulls this mask header into the common aggregate include set. Risks: multiple fields are semantically similar but not identical across HBW/LBW and read/write paths; the visible typo `WPLIT_WR_TST_TOLEN` is part of the generated ABI and should not be “corrected.” Study note: this is the main field reference for interpreting DMA fabric tuning registers.
