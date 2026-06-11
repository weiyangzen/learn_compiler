# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8186-apmixedsys.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8186-apmixedsys.c`
Purpose: MT8186 apmixed driver for PLL roots plus frequency-hopping aware registration. Important symbols/config: `plls[]` defines ARM, CCI, main, univ2, MSDC, MM, NNA, ADSP, MFG, TVD, and APLL1/2 PLLs; `pllfhs[]` maps a subset to FHCTL offsets using `FHCTL_PLLFH_V2`; probe allocates clock data, parses `mediatek,mt8186-fhctl`, registers PLL/FH pairs, and publishes the provider. Dependencies/integration: depends on `clk-fhctl.h`, `clk-pllfh.h`, `clk-pll.h`, and downstream consumers such as topckgen/mcu. Risks/study notes: AO-marked CPU PLLs are intentionally always-on roots; frequency-hopping metadata is a critical integration point for DVFS-capable domains.
