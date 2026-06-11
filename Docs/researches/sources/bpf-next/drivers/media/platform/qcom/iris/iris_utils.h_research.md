# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_utils.h

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_utils.h`
Declares utility helpers and a few small metadata/descriptor structs used by HFI or buffer paths. Important macro is `NUM_MBS_PER_FRAME(height, width)`, which is reused in capability checks and VPU frequency logic. Integration role is broad but simple; it mainly centralizes shared calculations and type conversions.
