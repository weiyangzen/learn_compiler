# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_vdec.h

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vdec.h`
Declares the decoder-facing API used by `iris_vidc.c` and `iris_vb2.c`. It cleanly splits generic V4L2 dispatch from decoder-specific logic. No standalone risk, but the breadth of functions shows how much of decoder behavior is implemented outside the shared ioctl layer.
