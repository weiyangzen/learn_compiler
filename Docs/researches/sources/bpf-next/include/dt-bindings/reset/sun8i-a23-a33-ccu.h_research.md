# Research: sources/bpf-next/include/dt-bindings/reset/sun8i-a23-a33-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun8i-a23-a33-ccu.h`
Purpose: Allwinner A23/A33 reset IDs for USB, MBUS, bus resets, media, codec, I2S, I2C, and UART. Important symbols are flat bus-level `RST_BUS_*` entries. Dependencies/integration: shared reset ABI for A23 and A33 families. Risks/study notes: shared-family headers simplify reuse but also constrain future ABI changes across both SoCs.
