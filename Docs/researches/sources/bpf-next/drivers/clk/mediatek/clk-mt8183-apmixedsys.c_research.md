# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8183-apmixedsys.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8183-apmixedsys.c`
Purpose: MT8183 apmixed provider for PLL roots plus a small gate bank controlling 26 MHz feeds into PLL-related blocks. Important symbols/config: `apmixed_clks[]` contains top-level 26 MHz gates, marking `apmixed_appll26m` critical; `plls[]` covers ARM, CCI, main, univ2, MFG, MSDC, TVD, MM, and APLL1/2, with divider tables for `armpll_*` and `mfgpll`; probe maps the resource, allocates clock data, registers PLLs then gates, and publishes the provider. Dependencies/integration: built in via `builtin_platform_driver`, so it is expected early; it is the root source for many parent strings in other MT8183 files. Risks/study notes: the critical `apmixed_appll26m` gate sits above all PLLs, so disabling it would be catastrophic; built-in registration means no explicit teardown path.
