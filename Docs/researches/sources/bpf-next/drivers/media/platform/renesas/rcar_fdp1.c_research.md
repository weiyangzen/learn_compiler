# Research: sources/bpf-next/drivers/media/platform/renesas/rcar_fdp1.c

Source group: `group-002203-94bf06f6a6f9`
Grouped report: `Docs/researches/groups/group-002203-94bf06f6a6f9_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rcar_fdp1.c`
- Purpose: V4L2 mem2mem driver for the Renesas FDP1 block, handling format conversion and field-based deinterlacing with hardware job pipelining.
- Important symbols: `struct fdp1_fmt`/`fdp1_formats[]` define supported RGB/YUV formats and hardware swap bits; `struct fdp1_ctx`, `fdp1_job`, `fdp1_field_buffer` model per-open state, deinterlace history, and queued HW work; large register/mode macro set drives RPF/WPF/IPC programming.
- Core flow: source `vb2` buffers are split into one or two fields in `fdp1_buf_prepare_field()`, staged in `fields_queue`, turned into `fdp1_job`s by `fdp1_prepare_job()`, programmed by `fdp1_configure_*()`, then completed from IRQ via `device_frame_end()`.
- Dependencies/integration: tightly coupled to V4L2 mem2mem, `videobuf2-dma-contig`, runtime PM, and optional `rcar_fcp`; format negotiation mirrors V4L2 queue semantics and propagates output-queue colorspace/geometry into capture.
- Risks: several paths are stateful and lock-heavy; correctness depends on `previous/active/next` field bookkeeping and `ctx->sequence`; adaptive mode allocates shared motion-mask DMA memory only on streamon; abort/stop paths have multiple queue drains and are easy regression points.
- Study notes: focus on `fdp1_set_format()` and field splitting first, then `fdp1_prepare_job()`/`fdp1_device_process()`/IRQ completion as the execution spine; LUT programming and IPC constants are static hardware setup, not policy logic.
