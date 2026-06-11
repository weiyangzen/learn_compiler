# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/flowring.c

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/flowring.c`
- Purpose: transmit flowring management for msgbuf-style transports, including hash-based flow lookup/creation, queueing, flow-control backpressure, and TDLS peer handling.
- Important symbols: `brcmf_flowring_lookup()/create()` hash flows by destination/fifo/ifidx, with special multicast and station-vs-AP modes; `brcmf_flowring_enqueue()/dequeue()` implement high/low watermark blocking; `brcmf_flowring_configure_addr_mode()` and TDLS helpers adjust routing semantics.
- Dependencies: relies on `struct brcmf_flowring` from `flowring.h`, `msgbuf.h` for remote deletion, interface lookup from `core.c`, and netdevice skb queues.
- Integration role: decouples transport TX scheduling from per-peer/per-priority queue management and signals netif queue stop/wake through `brcmf_txflowblock_if()`.
- Risks/study notes: hash table uses linear probing with no explicit tombstone state beyond zero MAC plus invalid ifidx; flow creation returns `-ENOMEM` in a `u32`, while failure sentinel is also a `u32` constant, so callers must interpret carefully. Watermark logic is intentionally lock-light and compensates with a recheck for races.
