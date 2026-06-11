# Research: sources/bpf-next/include/dt-bindings/clock/qcom,glymur-dispcc.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,glymur-dispcc.h`
- Display clock-controller binding for Glymur, exporting MDSS byte/ESC/PCLK/VSYNC/MDP clocks, four DP transmit blocks, PLLs, two GDSCs, and resets.
- This is a subsystem-local ABI for the display CC driver, not GCC. Study it by pipeline stage: AHB/core, DSI byte/esc, DP aux/link/pixel, then power/reset resources; risk is confusing similar DPTX instance clocks.
