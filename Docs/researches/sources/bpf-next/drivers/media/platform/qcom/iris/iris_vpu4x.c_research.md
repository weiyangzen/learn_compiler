# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu4x.c

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu4x.c`
Implements newer multi-domain VPU4x/APV power control, including genpd hardware-mode switching, per-domain enable/disable based on efuse-disabling of VPP/APV blocks, and line/reset sequences for hardware and APV bridges. Key symbols are efuse disable bits, `iris_vpu4x_genpd_set_hwmode()`, hardware/APV power helpers, and exported `iris_vpu4x_ops`. Integration role is to support platforms with split hardware power domains and extra clocks; main risks are complex rollback paths across several optional domains and heavy reliance on register/efuse semantics not validated in this file.
