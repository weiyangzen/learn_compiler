# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm8650-dispcc.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8650-dispcc.h`
Purpose: SM8650 display clock-controller ABI IDs. Key symbols: `DISP_CC_MDSS_*` clocks for AHB/byte/DPTX/MDP/PCLK/VSYNC, three resets, two GDSCs. Dependencies: none. Integration: DTS and DISP_CC drivers must agree on these numeric IDs. Risks/study: IDs are positional ABI; the include guard still says `SM8550`, which is a visible copy/paste maintenance risk.
