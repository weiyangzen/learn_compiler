# Research: sources/bpf-next/include/media/v4l2-mem2mem.h

Source group: `group-003828-587113e91beb`
Grouped report: `Docs/researches/groups/group-003828-587113e91beb_research.md`

## `sources/bpf-next/include/media/v4l2-mem2mem.h`
- Purpose/integration: the V4L2 memory-to-memory framework for codecs and other engines with OUTPUT and CAPTURE buffer queues. It defines the driver callback contract, per-instance context, queue bookkeeping, scheduler hooks, request helpers, and ready-list manipulation helpers.
- Key symbols/deps: `v4l2_m2m_ops` (`device_run`, optional `job_ready`, `job_abort`) drives scheduling; `v4l2_m2m_ctx` carries queue state, draining/last-buffer state, job flags, and driver private data; APIs cover queue multiplexing (`reqbufs/qbuf/dqbuf/streamon/off/mmap/poll`), scheduling (`try_schedule`, `job_finish`, `buf_done_and_job_finish`), and context/device lifetime (`init`, `ctx_init`, `get/put`, `release`). Depends heavily on `videobuf2-v4l2.h`.
- Risks/study notes: this framework encodes subtle state machines for draining, held capture buffers, and CAPTURE-not-streaming exceptions (`ignore_cap_streaming`). Drivers must use the right completion helper when `V4L2_BUF_CAP_SUPPORTS_M2M_HOLD_CAPTURE_BUF` is involved, or buffer lifetime/scheduling will be wrong.
