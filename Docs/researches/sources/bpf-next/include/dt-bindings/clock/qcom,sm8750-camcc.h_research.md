# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-camcc.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-camcc.h`
Purpose: SM8750 camera clock-controller ABI. Key symbols: large `CAM_CC_*` set for CAMNOC, CCI, CSI/CSID/CSIPHY, ICP, IFE-lite, IPE, JPEG, OFE, TFE, multiple PLLs, six GDSCs, and eight resets. Dependencies: none. Integration: camera pipeline DT nodes depend on these IDs for both functional and fabric clocks. Risks/study: heavy subsystem fan-out means channel naming and fast-AHB vs main-clock distinctions matter.
