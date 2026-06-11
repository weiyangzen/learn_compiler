# Research: sources/bpf-next/include/dt-bindings/reset/sun6i-a31-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun6i-a31-ccu.h`
Purpose: Allwinner A31 reset bindings covering USB PHYs, AHB1/APB1/APB2 bus resets, and multimedia/peripheral blocks. Important symbols show the transition to bus-qualified names like `RST_AHB1_*` and `RST_APB2_*`. Dependencies/integration: CCU reset namespace for A31. Risks/study notes: several subsystems have multiple functional slices (`BE`, `FE`, `DEU`, `DRC`), so media reset sequencing may need multiple IDs.
