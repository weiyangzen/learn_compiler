# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_msg_queue.c

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_msg_queue.c`
- Purpose: shared LAT/Core message-queue implementation for split-hardware decoders.
- Important symbols/configuration: `vdec_msg_queue_qbuf/dqbuf()`, UBE read/write pointer updates, `vdec_msg_queue_init()` allocation of per-lat buffers and general transfer buffer, and `vdec_msg_queue_core_work()` workqueue consumer for core decode.
- Dependencies: mem2mem context, workqueues, wait queues, MediaTek buffer allocators, codec-provided `core_decode_cb_t`.
- Integration role: decoders like VP9 LAT use this as the transport between LAT stage output and CORE stage execution. The queue owns reusable `vdec_lat_buf` objects and keeps per-instance buffer counts.
- Risks: concurrency-heavy code. Queue counts, `status`, and UBE pointers are updated under spinlocks or waitqueues; ordering bugs would corrupt the LAT/Core pipeline. Allocation sizes are codec- and resolution-sensitive but largely static here.
- Study notes: `empty_lat_buf` is a sentinel used to flush/drive core completion. AV1 gets extra `rd_mv_addr` and `tile_addr` allocations; other codecs ignore them.
