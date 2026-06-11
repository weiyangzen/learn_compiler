# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_n_regs.h

Source group: `group-000989-cf41cb4efd4c`
Grouped report: `Docs/researches/groups/group-000989-cf41cb4efd4c_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_n_regs.h`
- Purpose: auto-generated top-level register map for `DMA_IF_E_N`, labeled `DMA_IF`; this is the parent block for the east-north interface, distinct from the per-channel `down_ch*` router-control headers.
- Important symbols/configuration: global HBM credit counters and limiters (`HBM*_CRED_CNT`, `HBM_LIMITER_*`, `HBM_CRED_EN_*`); large access-policy windows for `SOB`, `DMA0`, and `DMA1` split into `MIN/MAX` and `R/W`, `PROT/PRIV`; hit/status registers (`*_HIT_*`); binning/CG controls (`*_BIN`, `SOB_CG_EN`); HBM I2C address and misc registers.
- Dependencies: this header defines only addresses; usable only with separate MMIO access code and whatever interprets `PROT`, `PRIV`, `SOB`, and bin semantics.
- Integration role: block-level policy and throttling surface for the DMA interface, covering credits, protection/privilege filtering, and diagnostic hit reporting for internal clients like `SOB`, `DMA0`, and `DMA1`.
- Risks: the repeated protection matrices are easy to misuse because only the client name and access class change; writing the wrong `MIN/MAX` half or read/write half would invert access policy.
- Study notes: unlike the `down_ch*` files, this one is less about routing tables and more about global crediting plus coarse access-control envelopes. The repeated pattern is `client -> min/max -> prot/priv -> read/write`.
