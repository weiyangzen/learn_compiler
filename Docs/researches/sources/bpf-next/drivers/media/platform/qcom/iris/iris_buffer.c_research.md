# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_buffer.c

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_buffer.c`
- Purpose: buffer sizing plus lifecycle for user/internal buffers. It computes raw/bitstream sizes, allocates DMA-backed internal buffers, queues/releases them through `hfi_ops`, and completes VB2 buffers back to V4L2 mem2mem.
- Important symbols/config: alignment constants (`Y_STRIDE_ALIGN`, `META_*`, `PIXELS_4K`), format-specific sizers `iris_yuv_buffer_size_nv12()` and `iris_yuv_buffer_size_qc08c()`, stream-dependent sizing in `iris_get_buffer_size()`, and buffer state bits (`BUF_ATTR_*`) enforced across create/queue/release/destroy paths.
- Dependencies/integration: driven by `iris_inst` formats/state, platform tables in `iris_platform_data` (`*_int_buf_tbl`, `get_vpu_buffer_size()`), firmware hooks in `iris_hfi_command_ops`, VB2/V4L2 m2m helpers, and power scaling via `iris_scale_power()`.
- Risks/study notes: size math is hardware-contract heavy and easy to regress if width/height/scanline rules change; queueing uses attribute flags as the state machine, so missed flag updates can leak or double-complete buffers; decoder DPB buffers are intentionally deferred until `IRIS_INST_STREAMING`; timestamp metadata restore uses a ring (`inst->tss`) and falls back to `metadata_idx`, so reordering behavior is worth tracing with `iris_set_ts_metadata()` / `iris_get_ts_metadata()`.
