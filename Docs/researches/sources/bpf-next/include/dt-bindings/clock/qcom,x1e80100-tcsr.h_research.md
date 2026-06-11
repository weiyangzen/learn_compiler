# Research: sources/bpf-next/include/dt-bindings/clock/qcom,x1e80100-tcsr.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,x1e80100-tcsr.h`
Purpose: X1E80100 TCSR reference-enable binding. Key symbols: clock-ref enables for multiple PCIe widths, USB3 MP lanes, USB2 lanes, UFS PHY, USB4, and eDP. Dependencies: none. Integration: sideband reference control for a platform with many external high-speed PHYs. Risks/study: names encode topology (`2L`, `8L`, `MP0`, etc.); board DTS must map those precisely.
