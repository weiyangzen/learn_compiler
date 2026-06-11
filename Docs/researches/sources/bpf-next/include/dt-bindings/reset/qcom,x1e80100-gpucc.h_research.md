# Research: sources/bpf-next/include/dt-bindings/reset/qcom,x1e80100-gpucc.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,x1e80100-gpucc.h`
Purpose: GPUCC reset IDs for X1E80100. Important symbols are similar to recent Qualcomm GPUCC headers but add `GPUCC_GPU_CC_CB_BCR`. Dependencies/integration: consumed by the X1E80100 GPUCC reset provider in DT. Risks/study notes: near-match with SM8450/SM8650 can mislead reviewers; the extra `CB` block is the obvious compatibility delta.
