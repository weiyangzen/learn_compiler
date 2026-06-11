# Research: sources/bpf-next/drivers/media/pci/pt3/pt3.h

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/pt3/pt3.h`
- Purpose: shared PT3 header defining register layout, I2C command buffer, DMA descriptor/data structures, board/adapter objects, per-FE static configuration, and cross-file prototypes.
- Important symbols/config: MMIO registers (`REG_*`, DMA offsets), I2C limits (`PT3_I2C_MAX`), DMA sizing constants (`DATA_XFER_SZ`, `DATA_BUF_XFERS`, `MAX_DATA_BUFS`), `struct xfer_desc`, `struct pt3_adapter`, and `struct pt3_board`.
- Dependencies/integration: consumed by `pt3.c`, `pt3_dma.c`, and `pt3_i2c.c`; includes tuner/demod configs for TC90522, MxL301RF, and QM1D1C0042.
- Risks/study notes: DMA geometry is constrained so transfers never cross 4 GiB and `(num_bufs * DATA_BUF_SZ)` stays TS-packet aligned; shared-power counters live on `pt3_board`, not per adapter.
