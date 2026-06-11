# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwsignal.c

Source group: `group-002785-3d5c8de92064`
Grouped report: `Docs/researches/groups/group-002785-3d5c8de92064_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwsignal.c`
- Purpose: implements the BDC firmware-signalling layer, where TLV headers inside data packets carry flow-control, tx-status, MAC descriptor, TIM, and AMPDU reorder metadata between host and firmware.
- Important symbols: TLV registry via `BRCMF_FWS_TLV_DEFLIST`, the per-packet control block `struct brcmf_skbuff_cb`, MAC state `struct brcmf_fws_mac_descriptor`, hanger bookkeeping for in-flight packets, and the main hooks `brcmf_fws_process_skb()`, `brcmf_fws_hdrpull()`, `brcmf_fws_bustxcomplete()`, `brcmf_fws_rxreorder()`.
- Dependencies/integration: sits directly on top of the proto/bus layer (`brcmf_proto_txdata`, `brcmf_proto_hdrpull`, bus txq helpers) and below cfg80211/netdev paths; attach registers firmware event handlers and interface add/remove hooks bind `brcmf_if` objects to FWS MAC descriptors.
- Risks: heavy async state with spinlock + workqueue + packet queues; correctness depends on hanger slot lifecycle, suppressed-packet reinsertion, credit return/borrowing, and txstatus interpretation. Any mismatch in tag fields or queue state can leak credits or double-free SKBs.
- Study notes: read it as a pipeline: attach/init -> interface descriptors -> enqueue (`process_skb`) -> dequeue worker/credit arbitration -> txstatus TLVs -> cleanup/reorder. The debugfs stats block is useful for understanding failure modes.
