# Research: sources/bpf-next/include/dt-bindings/clock/sprd,ums512-clk.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sprd,ums512-clk.h`
Purpose: UMS512 clock ABI spanning PMU gates, several analog PHY groups, AP/AP-AHB/AON/MM/GPU/AUDCP/APCPU-sec domains. Important symbols: extensive `CLK_*_NUM` terminators, distinct gate banks for AON/MM/AUDCP, and separate GPU functional/enable pairs. Dependencies/integration: each bank corresponds to a different clock/reset provider block in DT and driver code. Risks/study: this header is dense but systematic; study it by provider, not globally, because the same numeric IDs are reused per bank.
