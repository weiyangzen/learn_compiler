# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu3x.c

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu3x.c`
Implements power sequencing variants for VPU3x/33/35 hardware and exports `iris_vpu3_ops`, `iris_vpu33_ops`, and `iris_vpu35_ops`. Important logic covers hardware-idle polling, NoC low-power handshakes, reset toggling, controller power-off sequencing, freerun-clock usage on newer parts, and delegation to common helpers for domain/clock control. This is hardware-bringup-critical code; risks are timeout-heavy error paths that often proceed to forced shutdown anyway, strong dependence on platform tables for reset names/clock presence, and substantial SoC-specific sequencing encoded imperatively rather than table-driven.
