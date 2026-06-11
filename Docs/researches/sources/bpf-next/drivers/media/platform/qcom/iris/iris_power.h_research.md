# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_power.h

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_power.h`
Small public header exposing `iris_scale_power(struct iris_inst *inst)`. It exists so stream/buffer paths can trigger runtime PM, clock scaling, and interconnect voting without pulling in implementation details. No logic risk here beyond the importance of the side effects it hides.
