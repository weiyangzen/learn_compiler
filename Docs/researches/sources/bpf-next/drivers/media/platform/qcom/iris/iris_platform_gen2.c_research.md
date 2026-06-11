# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_gen2.c

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_platform_gen2.c`
Defines Gen2/3/4-ish platform data for `sm8550`, `sm8650`, `sm8750`, and `qcs8300`, plus the larger Gen2 capability model including AV1 decode and richer encoder controls. Important pieces are `inst_fw_cap_sm8550_dec/enc`, UBWC config, input/output property subscription arrays, and the exported platform records selecting different `vpu_ops`, buffer-size callbacks, reset tables, firmware names, and pipe counts. Integration role is central: these tables drive probe-time resource binding, per-instance control exposure, HFI property programming, and internal buffer requirements; main risks are duplicated structures with small deltas and capabilities with no `.set` handler or only partially wired semantics.
