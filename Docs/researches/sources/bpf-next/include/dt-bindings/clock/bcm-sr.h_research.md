# Research: sources/bpf-next/include/dt-bindings/clock/bcm-sr.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/bcm-sr.h`
Purpose: Broadcom Stingray clock/PLL channel ID definitions across many PLL blocks. Important symbols: `GENPLL0..6`, `LCPLL0/1/PCIE`, and `EMEMPLL0..2` channel lists. Dependencies/integration: used by Stingray DT and the corresponding clock driver, with one ID namespace per PLL provider. Risks/study notes: comments document intended functional groups, but the same base indices recur for each PLL; stability depends on keeping reserved channel positions, including repeated “EMEM0” comment text.
