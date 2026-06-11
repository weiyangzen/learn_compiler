# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00queue.h

Source group: `group-002852-9f3898eb15a0`
Grouped report: `Docs/researches/groups/group-002852-9f3898eb15a0_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00queue.h`
- Purpose: queue ABI/header for rt2x00. It defines frame sizes, queue IDs, per-skb descriptor metadata, RX/TX descriptor summaries, queue entry/queue structures, traversal macros, and descriptor endian helpers.
- Important symbols: `enum data_queue_qid`, `struct skb_frame_desc`, `struct rxdone_entry_desc`, `struct txdone_entry_desc`, `struct txentry_desc`, `struct queue_entry`, `struct data_queue`, queue traversal macros (`queue_for_each`, `tx_queue_for_each`, `rt2x00queue_for_each_entry`), and inline helpers for empty/full/available/threshold checks and descriptor word reads/writes.
- Dependencies: Linux prefetch, DMA and mac80211-related types defined through broader rt2x00 includes.
- Integration role: this header is the main contract shared by generic queue code, transport code, and chip drivers. Descriptor writers/readers and TX/RX completion code all consume these structures.
- Risks: `struct skb_frame_desc` must fit inside `IEEE80211_TX_INFO_DRIVER_DATA_SIZE`; the build-time assertion protects this ABI. Several enum values are effectively hardware-facing (`QID_*`, cipher/rate flags, descriptor flags), so changing them would be invasive. Queue length/count/index fields are only safe when updated with the expected locks.
- Study notes: `skb_frame_desc` is especially important because it is the handoff object between mac80211 skb state, generic queue logic, DMA mapping, and device-specific descriptor code.
