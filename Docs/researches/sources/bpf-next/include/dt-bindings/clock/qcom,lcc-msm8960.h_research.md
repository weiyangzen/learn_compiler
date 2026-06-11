# Research: sources/bpf-next/include/dt-bindings/clock/qcom,lcc-msm8960.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,lcc-msm8960.h`
- MSM8960 LCC binding for MI2S, PCM, SlimBus, and separate codec/spare I2S mic/speaker clock chains.
- It is clocks-only and more topology-oriented than most GCC files. Risks are mainly semantic: each I2S path has OSR/div/bit-div/bit clocks, and their ordering matters to consumers.
