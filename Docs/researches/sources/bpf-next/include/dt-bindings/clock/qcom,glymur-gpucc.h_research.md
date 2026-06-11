# Research: sources/bpf-next/include/dt-bindings/clock/qcom,glymur-gpucc.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,glymur-gpucc.h`
- Glymur GPU_CC binding with CX/GX/GMU/hub/memnoc clocks, PLL0, one CX GDSC, and reset lines.
- The asymmetry is notable: GX-related clocks exist but only a CX GDSC is defined here. Consumers must not infer missing domains; use only the explicit indices exposed by the file.
