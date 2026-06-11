# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_qcs8300.h

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_qcs8300.h`
Adds a single `platform_inst_cap_qcs8300` override used by `qcs8300_data` in `iris_platform_gen2.c`. It narrows max frame size to 4096x4096 and adjusts firmware cycle estimates versus `sm8550`. Low complexity, but because it is `static` data in a header, inclusion discipline matters and silent divergence from the main platform tables is easy.
