# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/ipoib_rx.c

Source group: `group-001982-b45305ce3a06`
Grouped report: `Docs/researches/groups/group-001982-b45305ce3a06_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/ipoib_rx.c`
- Purpose: small RX-side helper layer for building IPoIB `skb`s and managing HFI1 netdev receive queue initialization.
- Important symbols:
  - `copy_ipoib_buf()` sets `skb->protocol` from the payload, copies bytes, sets `mac_header` to the pseudo-header length, and strips `HFI1_IPOIB_ENCAP_LEN`.
  - `prepare_frag_skb()` uses `napi_alloc_frag()` + `build_skb()` for larger buffers and falls back to `napi_alloc_skb()`.
  - `hfi1_ipoib_prepare_skb()` chooses normal vs frag-backed skb based on `SKB_WITH_OVERHEAD(PAGE_SIZE)`.
  - `hfi1_ipoib_rxq_init()/deinit()` are thin wrappers over `hfi1_netdev_rx_init()/destroy()` plus AIP RSM init/deinit.
- Dependencies: uses NAPI skb allocation APIs, `netdev.h`, `ipoib.h`, and HFI1 AIP receive-side setup helpers.
- Integration role: converts HFI1 receive buffers into Linux networking packets and ties shared HFI1 receive queues to IPoIB device lifetime.
- Risks:
  - `copy_ipoib_buf()` assumes the protocol field is at the start of `data`; malformed encapsulation would mis-parse `skb->protocol`.
  - Large-frame allocation behavior depends on frag availability; failure falls back but can still drop on allocation failure.
- Study notes: RX queue setup is shared infrastructure, not per-netdev dedicated contexts; `enabled/netdevs` reference counting lives in `netdev_rx.c`.
