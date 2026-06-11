# Research: sources/bpf-next/include/dt-bindings/clock/qcom,glymur-videocc.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,glymur-videocc.h`
- Glymur VIDEO_CC binding for MVS0/MVS0C/MVS1 clocks, div/freerun/shift auxiliaries, PLL0, sleep/XO clocks, GDSCs, and resets.
- Study notes: there are three parallel resource namespaces here (clock, power domain, reset), each starting at zero. The main risk is crossing those namespaces when wiring DT properties.
