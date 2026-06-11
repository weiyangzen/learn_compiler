# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/proto.h

Source group: `group-002786-fb9130f7c6bd`
Grouped report: `Docs/researches/groups/group-002786-fb9130f7c6bd_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/proto.h`
- Purpose: protocol abstraction contract shared across the driver.
- Important symbols/configuration: `struct brcmf_proto` is a vtable for command transport, data transmit, address-mode config, TDLS peer updates, RX reorder, interface lifecycle hooks, init completion, and debugfs setup. `enum proto_addr_mode` distinguishes indirect vs direct addressing.
- Integration role: inline wrappers like `brcmf_proto_query_dcmd()`, `brcmf_proto_tx_queue_data()`, and `brcmf_proto_hdrpull()` let higher layers call protocol operations without backend knowledge. The wrappers also encode small policy, e.g. `hdrpull()` always receives a valid `ifp` pointer target.
- Dependencies: generic driver/interface types and `sk_buff`.
- Risks: wrappers assume `drvr->proto` and mandatory function pointers are valid, so attach-time validation in `proto.c` is critical. `brcmf_proto_is_reorder_skb()` aliases `skb->cb` into `struct brcmf_skb_reorder_data`, so any competing use of `skb->cb` must stay ABI-compatible.
- Study notes: this header is the best map of what a protocol backend must implement versus what is optional (`add_if`, `del_if`, `reset_if`, `init_done`).
