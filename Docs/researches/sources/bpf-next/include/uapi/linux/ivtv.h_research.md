# Research: sources/bpf-next/include/uapi/linux/ivtv.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/ivtv.h`
Purpose: userspace API for ivtv video capture/output driver private ioctls. Important symbols: `struct ivtv_dma_frame`, `IVTV_IOC_DMA_FRAME`, `IVTV_IOC_PASSTHROUGH_MODE`, and deprecated VBI type aliases mapped to V4L2 constants. Dependencies/integration: depends on `<linux/videodev2.h>` and V4L2 buffer/rect types; used for MPEG/YUV/passthrough driver-private control. Risks/study notes: comments describe hidden mode-switch behavior keyed on `y_source == NULL`; this is stateful and easy for userspace to misuse.
