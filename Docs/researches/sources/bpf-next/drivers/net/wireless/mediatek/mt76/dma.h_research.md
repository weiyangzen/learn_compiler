# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/dma.h

Source group: `group-002832-798216692101`
Grouped report: `Docs/researches/groups/group-002832-798216692101_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/dma.h`
- Purpose: shared DMA ABI/header for mt76 queue code, defining descriptor layouts, bitfields, ring register access, WED/NPU conditional register macros, and small helper inlines.
- Important symbols/config: `struct mt76_desc`, `struct mt76_wed_rro_desc`, `struct mt76_rro_rxdmad_c`, many `MT_DMA_CTL_*`/`MT_DMA_INFO_*` masks, `Q_READ/Q_WRITE`, `mt76_dma_reset_tx_queue()`, `mt76_dma_should_drop_buf()`, and `mt76_priv()`.
- Dependencies/integration/risk/study: used directly by `dma.c` and any code manipulating queue registers or interpreting descriptor flags. It is effectively the binary contract for ring metadata across plain MMIO, WED, and NPU builds. A visible risk is the `CONFIG_MT76_NPU` `Q_READ/Q_WRITE` macro bodies referencing `q->dev` instead of the formal `_q`, which makes correctness depend on call-site naming and is worth auditing closely.
