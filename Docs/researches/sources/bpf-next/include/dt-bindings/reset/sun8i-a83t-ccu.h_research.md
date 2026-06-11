# Research: sources/bpf-next/include/dt-bindings/reset/sun8i-a83t-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun8i-a83t-ccu.h`
Purpose: Allwinner A83T CCU reset bindings with USB, DRAM/MBUS, bus-level storage/media/network/display/audio, and serial resets. Important symbols include separate `RST_BUS_HDMI0`/`HDMI1` and multiple I2S/TDM lines. Dependencies/integration: flat CCU namespace used by A83T DTS. Risks/study notes: this file remains bus-reset centric; most resets are for bus access rather than isolated IP core state.
