# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/dma.c

Source group: `group-002788-416363a4b1b8`
Grouped report: `Docs/researches/groups/group-002788-416363a4b1b8_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/dma.c`
Purpose: implements the brcmsmac DMA engine for Broadcom D11 hardware, including ring allocation, descriptor programming, RX/TX queue management, reset/enable flows, and AMPDU-aware TX batching.

Important symbols/configuration:
- `struct dma64desc`: 64-bit hardware descriptor layout with `ctrl1/ctrl2/addrlow/addrhigh`.
- `struct dma_info`: private software state for one DMA engine pair; tracks rings, indices, address-extension/alignment quirks, RX sizing, and `brcms_ampdu_session`.
- Register/bitfield macros such as `DMA64TXREGOFFS`, `DMA64RXREGOFFS`, `D64_XC_*`, `D64_RC_*`, `D64_CTRL*`; these encode the hardware ABI.
- Ring constraints: `D64RINGALIGN_BITS`, `D64MAXRINGSZ`, `D64MAXDD`; indices assume power-of-two ring sizes via `xxd()`.
- Control flags in `dma.dmactrlflags`: `DMA_CTRL_PEN`, `DMA_CTRL_ROC`, `DMA_CTRL_RXMULTI`, `DMA_CTRL_UNFRAMED`.

Dependencies:
- Linux DMA/memory APIs: `dma_alloc_coherent`, `dma_map_single`, `dma_unmap_single`.
- BCMA register access: `bcma_read32/write32/set32/mask32/maskset32`.
- Network buffer handling: `sk_buff`, `sk_buff_head`, `brcmu_pkt_buf_get_skb/free_skb`.
- brcms common layer AMPDU helpers: `brcms_c_ampdu_*`.
- Debug/trace hooks: `brcms_dbg_dma`, `trace_brcms_ampdu_session`.

Integration role:
- `dma_attach()` builds the DMA context from chip/bus parameters and allocates rings.
- `dma_rxinit()/dma_rxfill()/dma_rx()` back the receive path.
- `dma_txinit()/dma_txfast()/dma_getnexttxp()/dma_txreclaim()` back the transmit completion path.
- Works as the low-level transport beneath the higher brcms core/mac80211 glue.

Risks:
- Ring math depends on descriptor count being a power of two; misuse would silently corrupt indexing.
- Hardware alignment/address-extension probing is runtime and chip-revision sensitive; wrong assumptions can break DMA on specific cores.
- `dma_txenq()` frees the skb on DMA mapping failure but only returns `void`, so callers only learn indirectly through later accounting.
- RX multi-buffer handling drops giant frames unless `DMA_CTRL_RXMULTI` is enabled.
- Several reset/idle decisions rely on hardware pointer/status consistency; bogus status paths are logged but not deeply recovered.

Study notes:
- Read `dma64_dd_upd()` and `_dma_ddtable_init()` first; they define how software state maps into hardware descriptors/registers.
- TX availability is not just free ring space: `dma_update_txavail()` subtracts queued AMPDU frames too.
- AMPDU aggregation is finalized lazily in `dma_txfast()`/`dma_kick_tx()` based on queue fullness or idle hardware.
