# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/msgbuf.c

Source group: `group-002785-3d5c8de92064`
Grouped report: `Docs/researches/groups/group-002785-3d5c8de92064_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/msgbuf.c`
- Purpose: implements the MSGBUF transport/protocol variant: control messages, DMA-backed tx/rx buffer posting, flow-ring creation/deletion, ioctl exchange, tx completion, and event/rx dispatch.
- Important symbols: message header structs (`msgbuf_*`), `struct brcmf_msgbuf`, pktid alloc/free helpers, lazy flowring creation (`brcmf_msgbuf_flowring_create()`), tx worker (`brcmf_msgbuf_txflow_worker()`), rx dispatcher (`brcmf_msgbuf_process_rx()`), and attach/detach entry points.
- Dependencies/integration: plugs into `drvr->proto` by installing `query_dcmd`, `set_dcmd`, `tx_queue_data`, address-mode, peer-management, and debugfs hooks; relies on `commonring`, `flowring`, DMA mapping, and bus-provided ring arrays.
- Risks: this is ABI-heavy and asynchronous. Request-id conventions differ by path (`pktid`, `pktid + 1`, special ioctl ID), so firmware/host mismatch would corrupt lifecycle tracking. DMA map/unmap and pktid reuse must stay exact. `brcmf_msgbuf_hdrpull()` and `brcmf_msgbuf_rxreorder()` are stubs here, so any BDC/FWS behavior is intentionally absent on this transport.
- Study notes: study in layers: pktid allocator -> control ioctl path -> flowring creation/work queue -> tx posting -> completion handling -> rx buffer refill policy. The constants in `msgbuf.h` explain the ring sizes this code assumes.
