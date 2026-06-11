# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm8650-tcsr.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8650-tcsr.h`
Purpose: tiny binding for TCSR clock-reference enable signals on SM8650. Key symbols: `TCSR_*_CLKREF_EN` for PCIe/UFS/USB2/USB3. Dependencies: none. Integration: board DTS uses these as controllable reference gates rather than frequency-producing clocks. Risks/study: minimal namespace, but still ABI-stable numbering.
