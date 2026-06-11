# Research: sources/bpf-next/include/media/v4l2-event.h

Source group: `group-003828-587113e91beb`
Grouped report: `Docs/researches/groups/group-003828-587113e91beb_research.md`

## `sources/bpf-next/include/media/v4l2-event.h`
- Purpose/integration: internal V4L2 event queueing/subscription API used by video devices and subdevices. It defines the per-subscriber ring buffer representation and the functions drivers/core use to subscribe, queue, dequeue, and wake event consumers.
- Key symbols/deps: `v4l2_kevent` is the queued event record; `v4l2_subscribed_event` tracks subscriber state, queue occupancy, and optional replace/merge callbacks via `v4l2_subscribed_event_ops`. Depends on `videodev2.h`, wait queues, and forward refs to `v4l2_fh`, `video_device`, and `v4l2_subdev`.
- Risks/study notes: event coalescing semantics are customizable through `replace`/`merge`, so consumers should not assume one queued kernel event per hardware change. The flexible array `events[] __counted_by(elems)` makes allocation size correctness important in implementations.
