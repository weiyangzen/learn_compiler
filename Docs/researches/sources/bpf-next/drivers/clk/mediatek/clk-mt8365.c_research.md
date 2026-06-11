# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8365.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365.c`
- Purpose: central MT8365 clock controller covering topckgen, infracfg, pericfg, and mcucfg data in one source.
- Key symbols/config: fixed roots, large factor tree, top muxes, audio dividers/gates, infra/peri gates, and a separate MCU composite mux; descriptors are selected by compatible and all share `mt8365_clk_lock`.
- Integration/deps/risks: this is the parent provider for nearly every MT8365 leaf driver. Study it together with `clk-mt8365-apmixedsys.c`; many mux tables contain `clk_null` filler entries, so only a subset of selector values correspond to usable parents.
