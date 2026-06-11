# Research: sources/bpf-next/include/dt-bindings/clock/mediatek,mt7981-clk.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt7981-clk.h`
MT7981 is another multi-block MediaTek binding covering TOPCKGEN, INFRACFG, APMIXEDSYS, two SGMIISYS instances, and ETHSYS. Important symbols are the many pre-divided top clocks and selector IDs plus very small local SGMII/Ethernet gate domains; integration is highly provider-specific, and study is easiest if you treat networking-related clocks (`NET*`, `SGM*`, `ETH_*`) as the file’s dominant theme.
