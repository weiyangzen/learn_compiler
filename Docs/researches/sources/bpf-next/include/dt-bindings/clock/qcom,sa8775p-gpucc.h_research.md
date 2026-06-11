# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sa8775p-gpucc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sa8775p-gpucc.h`
Purpose: SA8775P GPU CC binding. It exposes PLLs plus CX/hub/GMU/CB/FF/memnoc clocks, a fairly rich reset list, and CX/GX GDSCs. Risk: the reset names include the `GPUCC_GPU_CC_` prefix while clocks use `GPU_CC_`, so text-based tooling must not assume uniform naming.
