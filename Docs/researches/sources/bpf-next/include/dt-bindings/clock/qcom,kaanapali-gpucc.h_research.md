# Research: sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-gpucc.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-gpucc.h`
- Kaanapali GPU_CC binding with modern hub/GMU/CX/GX control clocks, PLL0, one CX power domain, and reset lines.
- Like Glymur, GX-related clocks exist without a separate GX GDSC entry here. Consumers should rely only on the exposed domain list, not on inferred symmetry.
