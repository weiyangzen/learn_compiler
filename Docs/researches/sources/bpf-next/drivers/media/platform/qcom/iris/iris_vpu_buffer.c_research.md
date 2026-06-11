# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu_buffer.c

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu_buffer.c`
Implements almost all internal buffer size/count calculations for decode and encode across multiple codecs and hardware generations. Important symbols are the many `hfi_buffer_*`/`size_*` helpers, per-generation dispatchers `iris_vpu_buf_size()`, `iris_vpu33_buf_size()`, `iris_vpu4x_buf_size()`, and count logic in `iris_vpu_buf_count()` / `output_min_count()`. This file integrates directly with instance init, stream-on, and platform data buffer-size callbacks; study risks are very high because formulas are opaque, numerically dense, and copied across generations, so mistakes would surface as firmware/hardware memory corruption, under-allocation, or hidden over-allocation rather than obvious control-path failures.
