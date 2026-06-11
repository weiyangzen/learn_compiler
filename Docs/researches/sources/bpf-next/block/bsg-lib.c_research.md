# Research: sources/bpf-next/block/bsg-lib.c

Source group: `group-000965-024a9e914a9c`
Grouped report: `Docs/researches/groups/group-000965-024a9e914a9c_research.md`

## `sources/bpf-next/block/bsg-lib.c`
- Helper library for building BSG-backed blk-mq queues. It converts generic block requests into `bsg_job` objects, handles user-buffer mapping, and delegates actual transport execution to driver-supplied callbacks.
- Main symbols: `struct bsg_set`, `bsg_transport_sg_io_fn()` for SG v4 passthrough, `bsg_job_get()/bsg_job_put()/bsg_job_done()`, `bsg_queue_rq()`, `bsg_setup_queue()`, and `bsg_remove_queue()`.
- Dependencies include blk-mq request allocation/completion, SG/SCSI UAPI, scatterlist mapping, and timeout support via `blk_should_fake_timeout()` and the queue timeout op.
- Integration role: low-level drivers call `bsg_setup_queue()` with `job_fn` and optional `timeout_fn`; this file wires that into a request queue plus the `bsg` character-device frontend from `bsg.c`.
- Risks: cleanup paths are intricate, especially for bidirectional requests (`bidi_rq`), user mappings, and request lifetime via `kref`; `bsg_prepare_job()` also depends on `nr_phys_segments` being valid when mapping payload SGs.
- Study note: follow the request lifecycle `bsg_queue_rq()` -> driver `job_fn` -> `bsg_job_done()` -> `bsg_complete()` -> `bsg_teardown_job()`.
