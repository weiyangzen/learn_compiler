# Research: sources/bpf-next/include/dt-bindings/clock/sprd,sc9860-clk.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sprd,sc9860-clk.h`
Purpose: Spreadtrum SC9860 clock IDs across PMU gates, PLL outputs, AP clocks, AON prediv clocks, and multiple gate banks. Important symbols: `*_NUM` macros delimit each bank, and several families expose both root PLLs and common divided outputs like `CLK_TWPLL_*`/`CLK_RPLL*_*`. Dependencies/integration: used by multiple clock-controller instances in DT, each expecting a specific bank’s numbering. Risks/study: names like `CLK_GPU` appear in multiple SoC headers but not multiple banks here; the bank-specific `*_NUM` markers are important for array sizing and validation.
