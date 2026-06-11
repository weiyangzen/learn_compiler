# Research: sources/bpf-next/include/dt-bindings/clock/bcm-ns2.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/bcm-ns2.h`
Purpose: Broadcom NS2 PLL channel ID header. Important symbols: `GENPLL_SCR`, `GENPLL_SW`, `LCPLL_DDR`, and `LCPLL_PORTS` channel sets. Dependencies/integration: DT consumers reference these IDs against the correct PLL provider node. Risks/study notes: local numbering resets per PLL block and several channels are marked unused, preserving hardware lane positions rather than presenting a dense logical clock list.
