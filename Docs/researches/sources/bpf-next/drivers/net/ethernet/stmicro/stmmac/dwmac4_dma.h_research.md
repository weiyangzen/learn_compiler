# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_dma.h

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_dma.h`
- Header for DWMAC4 DMA/channel register layout: system-bus and bus-mode offsets, per-channel register address helpers, interrupt mask bits for 4.00 and 4.10, ring/tail/watchdog/status registers, and prototypes for library routines implemented in `dwmac4_lib.c`.
- Integration role is the DMA-side ABI for all DWMAC4+ queue/channel operations. Study note: the comment says hardware supports up to 8 RX/TX channels, but `DMA_CHANNEL_NB_MAX` is set to `1`, which matters for helpers that iterate channels.
