# Research: sources/bpf-next/include/dt-bindings/clock/sprd,sc9863a-clk.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sprd,sc9863a-clk.h`
Purpose: Unisoc SC9863A binding constants for PMU, analog PHY groups, AP/AON clocks, and gate banks. Important symbols: analog PHY groups are split into separate logical providers (`G1`, `G4`, `G5`, `G7`), and the main digital side uses `CLK_AP_CLK_NUM`, `CLK_AON_CLK_NUM`, and gate-count macros. Dependencies/integration: DTS must reference the correct provider node for each analog or digital block. Risks/study: provider-local numbering restarts from zero repeatedly; mis-associating a consumer with the wrong provider is the main integration hazard.
