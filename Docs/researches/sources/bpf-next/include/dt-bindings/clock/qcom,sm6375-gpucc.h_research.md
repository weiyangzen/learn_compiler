# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm6375-gpucc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm6375-gpucc.h`
Purpose: SM6375 GPU CC binding. It provides PLLs, CX/GX/GMU/GFX3D clocks, one sleep clock, two GDSCs, and three resets including ACD-related lines. Risk: the header guard still says `BLAIR`, reflecting platform codename reuse; tooling should trust symbols, not guard text.
