# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-gcc.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8750-gcc.h`
Purpose: SM8750 GCC binding for top-level clocks, resets, and power domains. Key symbols: camera/display/EVA/GPU/PCIe/QUP/UFS/USB/video clocks, six GDSCs, and reset lines including EVA and AXI aresets. Dependencies: none. Integration: global source of clock/reset IDs for broad DT coverage. Risks/study: notable topology changes versus SM8650 include EVA block, reduced PCIe count, and renamed GPU fabric clocking.
