# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00queue.c

Source group: `group-002852-9f3898eb15a0`
Grouped report: `Docs/researches/groups/group-002852-9f3898eb15a0_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00queue.c`
- Purpose: shared queue engine for RX/TX/beacon handling, skb/DMA preparation, TX descriptor synthesis, queue state transitions, and queue memory allocation.
- Important symbols: `rt2x00queue_alloc_rxskb()` reserves descriptor/crypto headroom and optionally DMA-maps RX skbs. `rt2x00queue_create_tx_descriptor()` and helpers derive retry/ACK/burst/rate/HT/PLCP/crypto/sequence metadata from mac80211 state. `rt2x00queue_write_tx_frame()` is the central TX enqueue path. `rt2x00queue_update_beacon()`/`clear_beacon()` manage beacon queue entries. The rest of the file handles queue iteration, index maintenance, pause/unpause/start/stop/flush, and queue allocation/initialization.
- Dependencies: rt2x00lib, rt2x00 crypto helpers, mac80211 SKB control block semantics, Linux DMA/skbuff APIs, and driver callbacks in `ops->lib` and `ops->queue_init`.
- Integration role: this is the core state machine used by both USB and MMIO transports. Device drivers plug in queue sizes, descriptor writers, kick/flush/start/stop hooks, and entry-clearing logic.
- Risks: the software sequence-number path explicitly documents correctness issues for beacons and devices that cannot toggle seq generation per-frame. TX enqueue mutates skb layout for IV stripping, alignment, and L2 padding, so descriptor code must agree on exact framing. Queue full/threshold logic depends on lock discipline between `tx_lock`, `index_lock`, and TX-done paths. BAR tracking allocates at `GFP_ATOMIC`; allocation failure degrades status tracking rather than dropping the frame.
- Study notes: follow `rt2x00queue_write_tx_frame()` to understand end-to-end TX ownership transfer. For lifecycle, `allocate()` builds queue objects, `initialize()` allocates entries/skbs, and transport-specific initialize functions then attach DMA or URBs.
