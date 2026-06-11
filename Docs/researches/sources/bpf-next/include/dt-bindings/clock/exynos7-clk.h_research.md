# Research: sources/bpf-next/include/dt-bindings/clock/exynos7-clk.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/exynos7-clk.h`
Purpose: Exynos7 clock binding split by major clock domains (`TOPC`, `TOP0`, `TOP1`, `CCORE`, `PERIC0/1`, `PERIS`, `FSYS0/1`, `MSCL`, `AUD`). Important symbols: per-domain `*_NR_CLK` counts, domain-local clocks, and a mix of bus/peripheral/PHY clocks. Dependencies/integration: each domain acts like a distinct provider/namespace. Risks/study notes: many reused short names (`PCLK_*`, `SCLK_*`) depend entirely on the section; `*_NR_CLK` gives explicit sizing.
