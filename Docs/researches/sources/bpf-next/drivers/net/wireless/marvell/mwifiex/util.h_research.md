# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/util.h

Source group: `group-002831-380128bbb467`
Grouped report: `Docs/researches/groups/group-002831-380128bbb467_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/util.h`
- Purpose: small shared utility declarations/macros, especially skb control-block layout and debug-info offset helpers.
- Important symbols/configuration: `struct mwifiex_cb` overlays `skb->cb` with DMA mapping plus `mwifiex_rxinfo/txinfo`; `MWIFIEX_SKB_RXCB()` and `MWIFIEX_SKB_TXCB()` are the standard metadata accessors; `item_size/item_addr` and `adapter_item_size/adapter_item_addr` support `util.c` debug export; `le16_unaligned_add_cpu()` is a tiny unaligned helper.
- Dependencies: `sk_buff`, DMA types, and driver rx/tx-info structs defined elsewhere.
- Integration role: foundational header used throughout TX/RX and bus code for per-skb metadata access.
- Risks: `mwifiex_cb` must fit in `skb->cb`; only `MWIFIEX_SKB_RXCB()` enforces this with `BUILD_BUG_ON`, while TX accessor assumes the same invariant. Any growth in embedded info structs can silently break callers if the assertion is not kept representative.
- Study notes: this header explains how bus/core code pass BSS identity, flags, lengths, cookies, and DMA mappings alongside skbs without extra allocations.
