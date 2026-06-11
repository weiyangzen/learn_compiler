# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sdm845.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sdm845.h`
- Minimal SDM845 GPU_CC ABI exposing CX GMU/CXO/GMU source/PLL1, three resets, and CX/GX GDSCs.
- This is one of the leanest GPU_CC headers in the set. Dependencies are simple, but the sparse surface means any renumbering would be immediately ABI-breaking for DTs.
