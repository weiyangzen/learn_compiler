# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sc8280xp.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gpucc-sc8280xp.h`
- SC8280XP GPU_CC clock map adding freq-measure and VSENSE support on top of the usual PLL/GMU/hub/CXO clocks, plus CX/GX GDSCs.
- It is still compact relative to GCC, but more featureful than SC7280. Study the file as a control-plane binding for GMU/hub/power rather than a full shader-clock topology.
