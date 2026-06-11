# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_sm8750.h

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_sm8750.h`
Defines SM8750-specific reset and clock metadata, including extra AXI/freerun clocks absent on older parts. `sm8750_clk_table` maps abstract `platform_clk_type` values to DT names used by `iris_prepare_enable_clock()`, enabling the `iris_vpu35_ops` path to request additional clocks. Integration importance is high for bring-up; mismatch between table contents and `iris_vpu3x.c`/`iris_vpu4x.c` expectations would fail hardware power transitions.
