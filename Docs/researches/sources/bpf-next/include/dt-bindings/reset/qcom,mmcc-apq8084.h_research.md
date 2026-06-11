# Research: sources/bpf-next/include/dt-bindings/reset/qcom,mmcc-apq8084.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,mmcc-apq8084.h`
Purpose: Multimedia clock controller reset IDs for APQ8084. Important symbols target Venus/VPU/MDSS/camera/graphics and MMSS fabric resets. Dependencies/integration: separate MMCC provider from GCC; DT reset cells must reference the multimedia reset controller. Risks/study notes: many camera resets appear as per-subblock lines; grouping by pipeline stage is useful when tracing camera bring-up.
