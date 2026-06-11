# Research: sources/bpf-next/include/dt-bindings/clock/mt2701-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt2701-clk.h`
Purpose: MT2701 binding header spanning top clocks, PLLs, DDRPHY, infra, peri, audio, MM, image, video decode, HIF, Ethernet, G3D, and BDP domains. Important symbols are rich `CLK_TOP_*` derived clocks and selectors plus many subsystem-local `*_NR` terminators.
Dependencies/integration: maps DT clock specifiers to numerous provider blocks across multimedia-heavy MT2701 hardware. Risks/study notes: numbering often starts at `1` in subsystem sections rather than `0`; consumers/drivers must respect the exact ABI rather than normalize indexes.
