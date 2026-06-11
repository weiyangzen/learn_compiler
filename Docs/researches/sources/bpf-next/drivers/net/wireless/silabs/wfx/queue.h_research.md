# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/queue.h

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/queue.h`
- Purpose: declarations for TX queue structures and queue/pending APIs.
- Important symbols: `struct wfx_queue` with `normal`, `cab`, `offchan`, `pending_frames`, `priority`; plus the exported queue and pending-frame functions.
- Integration/risk/study notes: useful for understanding the three queue classes per AC and the lock/flush primitives used across the TX path.
