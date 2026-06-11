# Research: sources/bpf-next/include/dt-bindings/reset/sun20i-d1-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun20i-d1-ccu.h`
Purpose: Allwinner D1 CCU reset IDs for MBUS and many bus/peripheral domains. Important symbols follow the common Allwinner `RST_BUS_*` plus PHY-specific lines. Dependencies/integration: one CCU reset namespace used by DTS and CCU driver. Risks/study notes: this is a flat bus-reset model, so most IDs represent bus clock/reset gates rather than leaf-device-only resets.
