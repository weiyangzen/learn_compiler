# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_vidc.h

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vidc.h`
Small header exporting `iris_init_ops()`, `iris_open()`, and `iris_close()`. It marks `iris_vidc.c` as the boundary between platform core bring-up and the V4L2 user-facing layer. No standalone issues.
