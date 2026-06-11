# Research: sources/bpf-next/include/dt-bindings/clock/qcom,mmcc-sdm660.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,mmcc-sdm660.h`
Purpose: SDM660 MMCC binding for multimedia clocks, GDSCs, and two resets. It covers camera, display/DP, video, BIMC SMMU, throttling, and MMPLL sources in a single header, showing the mixed old/new style where most control is still clock-centric. Study note: some display byte interface clocks have paired divider outputs, which are easy to misread as standalone roots.
