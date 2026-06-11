# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_msg_queue.h

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_msg_queue.h`
- Purpose: declarations and shared structs for LAT/Core decode queueing.
- Important symbols/configuration: `NUM_BUFFER_COUNT` is 3; `struct vdec_lat_buf` carries per-frame aux buffers, metadata, and private codec state; `struct vdec_msg_queue` owns both LAT and CORE queues plus shared UBE addresses.
- Dependencies: VB2 V4L2 buffer types, `mtk_vcodec_mem`, wait queues, workqueues.
- Integration role: codec decoders embed/use `struct vdec_msg_queue` in `mtk_vcodec_dec_ctx` and size `private_data` per codec.
- Risks: field semantics are concurrency-sensitive, especially `is_last_frame`, `status`, and `wdma_*ptr_addr`.
- Study notes: queue context is split by hardware index rather than codec type.
