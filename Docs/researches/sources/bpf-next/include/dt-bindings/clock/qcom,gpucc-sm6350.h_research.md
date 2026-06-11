# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sm6350.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sm6350.h`
- SM6350 GPU_CC binding with PLL0/1, ACD/CX/GX/GMU/GFX3D clocks, a separate `CLK_HW` namespace (`GPU_CC_CRC_DIV`), and CX/GX GDSCs.
- The `CLK_HW` section is the main trap: it reuses `0` in its own namespace and is not interchangeable with the main clock IDs. Keep the four namespaces separate: clocks, `CLK_HW`, GDSCs, and any external reset definitions.
