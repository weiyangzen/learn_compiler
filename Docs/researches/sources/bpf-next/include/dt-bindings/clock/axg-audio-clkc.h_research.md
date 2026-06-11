# Research: sources/bpf-next/include/dt-bindings/clock/axg-audio-clkc.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/axg-audio-clkc.h`
Purpose: AXG audio clock-controller DT IDs for a large audio-specific clock tree. Important symbols: front-end/back-end bus clocks (`FRDDR_*`, `TODDR_*`), TDM/SPDIF/PDM paths, master `MCLK`/`SCLK`/`LRCLK` families, selector/divider leaves, and newer blocks like `EARCRX`. Dependencies/integration: paired with the AXG audio clock driver and referenced by audio subsystem DT consumers. Risks/study notes: IDs start at `29`, implying reserved earlier slots outside this prompt; the file exposes many internal topology nodes, so use requires understanding whether a consumer expects a leaf functional clock or an internal mux/div.
