# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_usb.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_usb.c`
Purpose: shared USB transport helpers for MT792x, including vendor register access, power-on, WFDMA/UDMA init, WFSYS reset, init reset, disconnect, and stop paths.

Important symbols/configuration: USB register accessors (`mt792xu_rr/wr/rmw/copy`); `mt792xu_mcu_power_on()`; `mt792xu_wfdma_init()` and DMA quota/prefetch programming; per-chip USB WFSYS reset descriptors (`mt7921_wfsys_desc`, `mt7925_wfsys_desc`); `mt792xu_dma_init()` and `mt792xu_wfsys_reset()`.

Dependencies/integration: used directly by `mt7925/usb.c` through its bus ops and hif ops. Bridges generic `mt792x_dev` with USB vendor requests and UDMA programming.

Risks/study notes: reset logic differs by chip, with MT7925 using dedicated CBTOP/WFSYS done addresses. Endpoint reset options and RX event EP4 switching are transport quirks worth tracing for USB stability/debugging.
