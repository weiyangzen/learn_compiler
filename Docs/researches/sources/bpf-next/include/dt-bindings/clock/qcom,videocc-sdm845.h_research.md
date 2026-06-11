# Research: sources/bpf-next/include/dt-bindings/clock/qcom,videocc-sdm845.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,videocc-sdm845.h`
Purpose: SDM845 video clock/reset/GDSC binding. Key symbols: APB/AT/QDSS/VCODEC/VENUS clocks, `VIDEO_PLL0`, four resets, and three GDSCs. Dependencies: none. Integration: older but fuller ABI, covering both debug/trace and video engines. Risks/study: unlike newer headers, some clocks are “registers” rather than functional outputs, reflecting older driver conventions.
