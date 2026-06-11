# Research: sources/bpf-next/include/dt-bindings/reset/sun50i-a100-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun50i-a100-ccu.h`
Purpose: Allwinner A100 CCU reset map for buses, media, storage, audio, USB, and display. Important symbols follow the later Allwinner pattern of `RST_MBUS`, `RST_BUS_*`, and PHY resets. Dependencies/integration: standard flat CCU reset namespace for A100. Risks/study notes: multiple DPSS tops and CSI/ISP split hint at newer display/camera partitioning relative to older sunxi parts.
