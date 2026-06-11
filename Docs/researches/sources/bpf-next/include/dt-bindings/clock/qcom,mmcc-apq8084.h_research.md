# Research: sources/bpf-next/include/dt-bindings/clock/qcom,mmcc-apq8084.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,mmcc-apq8084.h`
Purpose: legacy APQ8084 MMCC binding, where one multimedia clock controller covers camera, display, GPU, and Venus/video resources. Important symbols include MMPLLs, many source clocks, CAMSS/MDSS/OXILI/VENUS runtime clocks, and GDSC IDs; this older flat layout reflects pre-split subsystem clocking. Study note: there are no explicit reset IDs here, so DTS use is mostly clock/GDSC indexing.
