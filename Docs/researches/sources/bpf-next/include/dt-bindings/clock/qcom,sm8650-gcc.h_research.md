# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm8650-gcc.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8650-gcc.h`
Purpose: SM8650 global clock-controller ID map for major SoC fabrics and peripherals. Key symbols: `GCC_*` clocks spanning camera/display/GPU/PCIe/QUP/UFS/USB/video, reset IDs, and power-domain IDs. Dependencies: none. Integration: central binding used by many DT nodes referencing GCC-managed clocks/resets/GDSCs. Risks/study: very dense flat numbering makes off-by-one mistakes expensive; consumers must preserve exact family ordering.
