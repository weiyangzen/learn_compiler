# Research: sources/bpf-next/drivers/md/dm-vdo/flush.c

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/flush.c`
Purpose: implements flush-request aggregation, generation tracking, cross-zone notification, and eventual submission of flush bios to the backing device. Important symbols: `struct flusher`, `vdo_make_flusher()`, `vdo_launch_flush()`, `vdo_complete_flushes()`, `vdo_drain_flusher()`, notification pipeline `notify_flush()` -> `increment_generation()` -> `flush_packer_callback()` -> `finish_notification()`. Dependencies/integration: ties together admin-state, wait queues, completions, logical zones, packer, bio submission, and thread routing; it is the coordination point that ensures writes older than a flush generation are quiesced before the flush bio is passed through. Risks/study notes: correctness depends on single-threaded flusher execution plus spinlock protection only around waiting bios; generation ordering invariants are asserted, allocation failure defers flush creation via `waiting_flush_bios`, and drain completion depends on both pending flush queue emptiness and no waiting bios.
