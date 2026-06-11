# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu2.c

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu2.c`
Defines Gen1/Gen2-style `iris_vpu2_ops` and its frequency model. `iris_vpu2_calc_freq()` estimates required clock from macroblocks/sec, VPP cycles, VSP cycles, and input data size, then returns the worse of the two paths. Integration is through `platform_data->vpu_ops`; risk is that the formula is fixed to `DEFAULT_FPS` and static cycle constants, so correctness depends entirely on platform caps and external rate scaling compensating elsewhere.
