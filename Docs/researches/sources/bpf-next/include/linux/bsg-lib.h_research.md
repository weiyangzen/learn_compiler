# Research: sources/bpf-next/include/linux/bsg-lib.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/bsg-lib.h`
Purpose: public helper API for block SCSI generic (BSG) queue/job handling used by transport drivers. Core types are `struct bsg_buffer`, `struct bsg_job`, callback typedefs `bsg_job_fn`/`bsg_timeout_fn`, and lifecycle helpers like `bsg_setup_queue()` and `bsg_job_done()`. Dependency is the block layer (`linux/blkdev.h`) plus request/bio/scatterlist types reached transitively; integration role is bridging driver-specific request/reply payloads with block request queues. Risk/study notes: `reply_len` is an in/out field with explicit completion semantics, and BIDI support (`bidi_rq`, `bidi_bio`) means drivers must track both directions correctly.
