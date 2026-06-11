# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800mmio.h

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800mmio.h`
- Purpose: MMIO-specific register-offset helpers, TX/RX descriptor sizes, descriptor field definitions, and function prototypes.
- Important symbols: `TX_BASE_PTR/TX_MAX_CNT/TX_CTX_IDX/TX_DTX_IDX` queue-register macros; `TXD_DESC_SIZE`, `RXD_DESC_SIZE`; `TXD_W*` and `RXD_W*` field masks describing on-wire/in-memory DMA descriptor format.
- Dependencies: relies on `FIELD32()` machinery from shared register headers and on queue/IRQ types from the RT2X00 core.
- Integration role: consumed by `rt2800mmio.c` to assemble and decode descriptors and to compute per-queue register blocks.
- Risks: these constants are ABI-like for the device DMA engine; any bitfield mistake silently corrupts TX/RX processing. `QSEL` comments matter because the driver hardcodes `2` for EDCA in TX descriptors.
- Study notes: compare these RX descriptor bits with USB’s `rt2800usb.h`; they are similar semantically but not layout-compatible.
