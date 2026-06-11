# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_buffer.h

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_buffer.h`
- Purpose: declares the driver-side buffer model and buffer API used by queueing, HFI command paths, and instance code.
- Important symbols/config: `enum iris_buffer_type` defines public/internal buffer classes; `enum iris_buffer_attributes` is the per-buffer state machine; `struct iris_buffer` embeds `struct vb2_v4l2_buffer` and DMA metadata; `to_iris_buffer()` is the core bridge from VB2 objects to driver buffers.
- Dependencies/integration: includes VB2/V4L2 headers and forward-declares `struct iris_inst`; function prototypes line up with `iris_buffer.c` and are consumed by common/HFI/instance code.
- Risks/study notes: `attr` is typed as an enum but used as a bitmask container; callers must treat it as flags, not a single enum value.
