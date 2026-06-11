# Research: sources/bpf-next/include/dt-bindings/clock/qcom,videocc-sc7180.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,videocc-sc7180.h`
Purpose: SC7180 video clock binding. Key symbols: `VIDEO_PLL0`, Venus/VCODEC AXI/core clocks, XO clock, and two GDSCs. Dependencies: none. Integration: older Venus-centric naming, simpler than later MVS-based Qualcomm video blocks. Risks/study: no reset IDs exported here, so reset control is outside this header or not modeled.
