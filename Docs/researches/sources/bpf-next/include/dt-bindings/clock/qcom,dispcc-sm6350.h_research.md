# Research: sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sm6350.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sm6350.h`
Purpose: SM6350 DISP_CC binding. It resembles SC7180/SM6125 but includes DP link divider, RSCC clocks, sleep clock, and a pair of resets. Integration role is the same Qualcomm display ABI. Risk/study note: this header is compact but still separates source, divider, and branch clocks; consumers should use the exported branch IDs, not infer parent/source IDs.
