# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/dma.c

Source group: `group-002772-170b190d76ca`
Grouped report: `Docs/researches/groups/group-002772-170b190d76ca_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/dma.c`
- **Purpose:** DMA transport implementation for `b43`: descriptor formats, ring allocation, controller setup/reset, TX mapping, RX replenishment, and TX status completion.
- **Important symbols/config:** Separate ops tables for 32-bit and 64-bit DMA (`dma32_ops`, `dma64_ops`); ring constructors/destructors (`b43_setup_dmaring()`, `b43_destroy_dmaring()`); main entry points `b43_dma_init()`, `b43_dma_tx()`, `b43_dma_rx()`, `b43_dma_handle_txstatus()`, and suspend/resume helpers.
- **Integration role:** One of the two packet I/O backends (`DMA` vs `PIO`). TX queues are mapped to AC rings; RX ring 0 is configured using firmware-header-format-dependent buffer/frame offsets. Completion feeds back into mac80211 with `ieee80211_tx_status_skb()`.
- **Dependencies:** DMA mapping API, bus MMIO helpers from `b43.h`, firmware format metadata (`dev->fw.hdr_format`), TX header generation/status translation from unseen `xmit/main` code, and queue management in `b43_wl`.
- **Behavioral notes:** TX consumes two slots per frame (driver-generated TX header + payload). Cookies encode ring index and slot in 16 bits. RX buffers are intentionally “poisoned” to detect DMA failures. There are explicit workarounds for address-translation quirks and hardware requiring 8 KiB-aligned ring memory for 64-bit DMA.
- **Risks:** Complex ownership and recovery logic: mapping failures fall back to `GFP_DMA` bounce buffers; out-of-order TX status can trigger controller restart for open firmware; RX oversize frames are dropped; a mistaken ring/accounting bug would leak SKBs or stall queues.
- **Study notes:** Key sequences are `b43_dma_init()` -> `b43_setup_dmaring()` -> `dmacontroller_setup()` for bring-up, and `b43_dma_tx()` / `b43_dma_handle_txstatus()` for the TX lifecycle.
