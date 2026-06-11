# Research: sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-tegra-io-pad.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-tegra-io-pad.h`
Purpose: Tegra I/O pad source-voltage selector constants. Important symbols: `TEGRA_IO_PAD_VOLTAGE_1V8` and `TEGRA_IO_PAD_VOLTAGE_3V3`. Dependencies: none. Integration: DTS pad configuration nodes use these values for Tegra pad-voltage properties. Risks/study: tiny header but ABI-sensitive; only two legal source-rail levels are exposed here.
