# Research: sources/bpf-next/drivers/media/dvb-core/dvb_vb2.c

Source group: `group-002105-8ed98f30cd48`
Grouped report: `Docs/researches/groups/group-002105-8ed98f30cd48_research.md`

## `sources/bpf-next/drivers/media/dvb-core/dvb_vb2.c`
Purpose: thin videobuf2 adapter for DVB demux/DVR-style capture buffers using `vb2-vmalloc`.

Important symbols/configuration:
- `DVB_V2_MAX_SIZE` caps requested buffer size to `4096 * 188`.
- Module param `vb2_debug` controls logging.
- `struct dvb_vb2_ctx` is external but clearly expected to hold queue state, spinlock, pending buffer list, streaming flags, current in-progress buffer, counters, and per-buffer flags.
- VB2 ops: `_queue_setup`, `_buffer_prepare`, `_buffer_queue`, `_start_streaming`, `_stop_streaming`.
- Public helpers: `dvb_vb2_init/release`, `stream_on/off`, `fill_buffer`, `reqbufs`, `querybuf`, `expbuf`, `qbuf`, `dqbuf`, `mmap`, `poll`.

Dependencies:
- Videobuf2 core APIs and `vb2_vmalloc_memops`.
- Demux buffer ABI types from `<media/dvb_vb2.h>` / `<media/dvbdev.h>`.

Integration role:
- Gives DVB code a standard MMAP-based buffer queue for userspace capture consumers.
- `dvb_vb2_fill_buffer()` is the key producer-side API: it copies demuxed bytes into queued vb2 buffers and completes them when full or on flush.

Risks:
- `dvb_vb2_fill_buffer()` tracks partial writes in `ctx->buf`/`remain`/`offset`; producers must call it consistently and respect `flush`.
- On stream-off, queued buffers are completed with `VB2_BUF_STATE_ERROR`; userspace must handle abrupt teardown.
- Only `VB2_MMAP` is supported here.

Study notes:
- This file is an adapter layer, not a demux itself.
- `dqbuf` propagates aggregated `ctx->flags` into `dmx_buffer.flags`, then clears them, so buffer-level status is edge-triggered.
