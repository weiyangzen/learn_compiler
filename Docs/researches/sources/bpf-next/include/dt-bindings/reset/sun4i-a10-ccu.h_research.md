# Research: sources/bpf-next/include/dt-bindings/reset/sun4i-a10-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun4i-a10-ccu.h`
Purpose: Early Allwinner A10 reset bindings, limited mostly to USB PHY and display/media engines. Important symbols are simple `RST_*` entries without bus-prefix granularity. Dependencies/integration: flat CCU reset namespace for legacy A10 platforms. Risks/study notes: unlike later Allwinner headers, this one is not bus-centric; comparisons across generations need care.
