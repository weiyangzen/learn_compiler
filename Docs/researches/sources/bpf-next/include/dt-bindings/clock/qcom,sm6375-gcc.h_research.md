# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm6375-gcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm6375-gcc.h`
Purpose: SM6375 GCC binding with unusually detailed CAMSS clocks alongside the standard shared infrastructure clocks. It includes PLLs, camera sub-block clocks, display/GPU/QUP/SDCC/UFS/USB/video resources, resets, and several MMU-vote GDSCs. Study note: camera clocks are exported here rather than via a separate CAMCC, so DTS must not assume subsystem split by SoC generation.
