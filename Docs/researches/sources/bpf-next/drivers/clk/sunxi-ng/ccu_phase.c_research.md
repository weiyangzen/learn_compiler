# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_phase.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_phase.c`
Purpose: phase-only clock ops used mainly for MMC sample/output tuning clocks. Important symbols/config: phase encoding treats delay `0` as `180` degrees, derives phase step from parent/grandparent rate ratio, and writes raw delay bits under the shared lock. Dependencies/integration: phase clocks sit on top of a parent divider clock and assume the parent’s parent is the reference PLL. Risks/study notes: the degree granularity is not fixed; it depends on the current parent divider, so phase meaning changes when the main module clock rate changes.
