# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/queue.c

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/queue.c`
- Purpose: queueing layer between mac80211 TX submission and BH firmware transmission, plus pending-frame tracking for confirmations and flush.
- Important symbols: `wfx_tx_lock()/unlock()/flush()`, `wfx_tx_queues_init()`, `wfx_tx_queues_put()`, `wfx_tx_queues_get()`, `wfx_pending_get()/drop()/dump_old_frames()`, and CAB/offchannel selection policy.
- Integration/risk/study notes: concurrency and fairness are the main concerns. Risks include pending-frame counter consistency, scan-time suppression of normal/CAB traffic, and the custom queue-weighting heuristic based on `pending_frames * priority`. Study with `data_tx.c` and `bh.c`.
