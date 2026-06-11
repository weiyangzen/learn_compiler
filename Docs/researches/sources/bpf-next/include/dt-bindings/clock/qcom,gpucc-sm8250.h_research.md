# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sm8250.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sm8250.h`
- SM8250 GPU_CC binding similar to SM8150 but with an added HLOS1 GPU SMMU vote clock and reset set including ACD.
- Important for integration because later SoCs start depending on SMMU vote clocks as explicit DT resources. Risk is straightforward ABI drift if older DTs are copied onto this platform without adjusting IDs.
