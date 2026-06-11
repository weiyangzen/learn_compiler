# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_venc.c

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_venc.c`
Implements encoder instance defaults, format enumeration/negotiation, crop/selection, frame-rate and operating-rate control, stream-on sequences, qbuf handling, and encoder drain START/STOP commands. Important behavior includes separate raw-input and coded-output format models, scaling detection via mismatched input/output sizes, per-session `frame_rate` vs `operating_rate`, and post-change capacity revalidation through `iris_check_core_mbpf()` / `iris_check_core_mbps()`. Integration role is the encoder-specific side of the driver; visible risks are loose coupling between crop/output size updates and buffer sizing, some format logic using codec-specific alignment assumptions, and `iris_scale_power()` return value again ignored on qbuf/stop paths.
