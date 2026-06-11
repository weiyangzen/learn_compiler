# Research: sources/bpf-next/include/dt-bindings/clock/mt8186-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt8186-clk.h`
Purpose: MT8186 binding header spanning MCUSYS, topckgen, infra AO, apmixed, I2C wrapper, GPU, MM, WPE, image, video, camera, MDP, and IPE domains. Important symbols include broad top mux coverage, per-wrapper I2C IDs, and modern multimedia pipeline blocks (`WPESYS`, `MDPSYS`).
Dependencies/integration: binds DT consumers to many independent controller nodes and subsystem gates. Risks/study notes: `INFRACFG_AO` is very large and includes both genuine peripheral clocks and bus/interface clocks; names such as `*_SRC`, `*_SELF`, and `*_BCLK` matter for selecting the right consumer parent.
