# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-tcsr.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-tcsr.h`
Purpose: SM8750 TCSR reference-enable binding. Key symbols: four `CLKREF_EN` IDs for PCIe, UFS, USB2, USB3. Dependencies: none. Integration: very small sideband clock-control ABI. Risks/study: compared with SM8650, this drops extra PCIe/UFS-pad distinctions, so board DTS must match the newer simplification.
