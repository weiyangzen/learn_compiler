# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_s_regs.h

Source group: `group-000990-6d49d5e767a3`
Grouped report: `Docs/researches/groups/group-000990-6d49d5e767a3_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_s_regs.h`
Auto-generated top-level register map for the south write DMA interface, `DMA_IF_W_S` (`DMA_IF` prototype), with global offsets rooted at `0x480000`. It is the south analogue of `dma_if_w_n_regs.h`.

The visible organization is the same as the north global block: HBM read/write credit counters, HBM limiter and enable registers, large protection/privilege configuration tables for `SOB`, `DMA0`, and `DMA1`, hit-report registers for those policy tables, and a small tail of binning/configuration registers (`HBM_BIN`, `MME_BIN`, `TPC_BIN`, `DMA_BIN`), `SOB_CG_EN`, HBM I2C addresses, and `HBM_MISC`. The repeated 16-element arrays imply configurable region slots or policy entries, but this header alone does not define their semantics.

Dependencies are limited to macro expansion; integration is through other habanalabs Gaudi driver code that interprets these offsets and applies per-field values. This file sits at the global-control layer for the south-side write DMA path, while the `DOWN_CH*` south headers represent lower-level per-channel control blocks.

Risks mirror the north global file: dense repetitive definitions, no type safety, no reset/bitfield info, and easy confusion between `DMA0`/`DMA1` or `RPROT`/`RPRIV` families. Study note: if tracing initialization or fault handling, this header is the likely source for top-level gating, policy ranges, and violation-hit status on the south side.
