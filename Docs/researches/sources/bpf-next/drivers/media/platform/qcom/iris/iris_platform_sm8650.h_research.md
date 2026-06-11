# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_sm8650.h

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_sm8650.h`
Supplies SM8650-specific reset name arrays: `sm8650_clk_reset_table` and `sm8650_controller_reset_table`. These are consumed by `sm8650_data` and later by reset bulk acquisition in probe. Risk is mostly DT-name coupling; a bad reset name breaks controller or hardware power sequencing later in `iris_vpu3x.c`.
