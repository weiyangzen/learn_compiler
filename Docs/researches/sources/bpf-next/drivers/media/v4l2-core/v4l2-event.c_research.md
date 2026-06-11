# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-event.c

Source group: `group-002272-7d3d09e22b14`
Grouped report: `Docs/researches/groups/group-002272-7d3d09e22b14_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-event.c`
- Purpose: per-filehandle V4L2 event subscription, queuing, dequeue, overflow handling, and source-change event coalescing.
- Important symbols: `v4l2_event_dequeue()`, `v4l2_event_queue()`, `v4l2_event_queue_fh()`, `v4l2_event_subscribe()`, `v4l2_event_unsubscribe()`, `v4l2_event_unsubscribe_all()`, `v4l2_src_change_event_subscribe()`, internal ring helpers `sev_pos()` and `__v4l2_event_queue_fh()`.
- Dependencies: `struct v4l2_fh`, `struct video_device`, waitqueues, `fh_lock`, and optional per-event ops (`add`, `del`, `replace`, `merge`).
- Integration role: this is the shared event transport used by ioctl `VIDIOC_DQEVENT` and driver event producers; it lets one device fan out events to many open filehandles.
- Risks: queue-overflow behavior depends on `elems` and custom `replace`/`merge` callbacks; a bad callback can silently lose payload semantics. Timestamp conversion is deferred until dequeue, not stored as `timespec64`.
- Study notes: subscription state lives under both `subscribe_lock` and `fh_lock`; the lock ordering here matters if debugging deadlocks or missed wakeups.
