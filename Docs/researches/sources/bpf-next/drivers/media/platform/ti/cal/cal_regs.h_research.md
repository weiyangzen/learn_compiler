# Research: sources/bpf-next/drivers/media/platform/ti/cal/cal_regs.h

Source group: `group-002219-8dc8ac96fcd6`
Grouped report: `Docs/researches/groups/group-002219-8dc8ac96fcd6_research.md`

## `sources/bpf-next/drivers/media/platform/ti/cal/cal_regs.h`
- Purpose: register map and bitfield definitions for CAL, WDMA, CSI2 contexts/PHY, and CAMERRX control-module programming, plus the documented DRA72 pre-ES2 LDO erratum flag.
- Important symbols: offsets such as `CAL_WR_DMA_CTRL()`, `CAL_CSI2_CTX()`, `CAL_CSI2_STATUS()`, `CAL_PIX_PROC()`, IRQ masks, DMA mode/pattern fields, CSI2 context packing/datatype fields, and `DRA72_CAL_PRE_ES2_LDO_DISABLE`.
- Dependencies: generic kernel bit macros (`BIT`, `GENMASK`) and consumers in `cal.c`.
- Integration role: hardware contract for the driver’s programming model. `cal_ctx_*_config()` in `cal.c` writes these fields directly.
- Risks: field encodings are low-level and reused across several code paths; mismatching stride/XSIZE units or datatype/packing fields would silently corrupt captures.
- Study notes: pair this with `cal_ctx_csi2_config()`, `cal_ctx_pix_proc_config()`, and `cal_ctx_wr_dma_config()` to see which fields are actually exercised.
