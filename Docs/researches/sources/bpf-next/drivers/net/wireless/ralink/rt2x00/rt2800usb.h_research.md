# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800usb.h

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800usb.h`
- Purpose: USB-specific firmware base and TX/RX descriptor format definitions.
- Important symbols: `FIRMWARE_RT2870`, `FIRMWARE_IMAGE_BASE`, `TXINFO_DESC_SIZE`, `RXINFO_DESC_SIZE`, `TXINFO_W0_*`, `RXINFO_W0_*`, `RXD_W0_*`.
- Dependencies: used directly by `rt2800usb.c` and indirectly by shared TX/RX processing assumptions in the core.
- Integration role: defines the binary contract between USB buffers and RT2800 USB silicon.
- Risks: USB RX descriptor fields are packed differently from MMIO, despite similar semantic names; reusing MMIO assumptions here would be wrong.
- Study notes: `TXINFO_W0_USB_DMA_TX_PKT_LEN` excludes the TXINFO header itself; that detail drives `rt2800usb_write_tx_desc`.
