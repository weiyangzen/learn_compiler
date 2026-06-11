# Research: sources/bpf-next/include/dt-bindings/clock/bcm-nsp.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/bcm-nsp.h`
Purpose: Broadcom NSP clock channel IDs for `GENPLL` and `LCPLL0`. Important symbols: `BCM_NSP_GENPLL_*` network/storage clocks and `BCM_NSP_LCPLL0_*` PHY/SDIO/DDR clocks. Dependencies/integration: used with per-provider phandles in the NSP clock framework. Risks/study notes: extremely small file, but namespaces still restart at zero; consumers must bind to the right provider block.
