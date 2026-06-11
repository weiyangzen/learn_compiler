# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-ovl1.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-ovl1.c`
- Purpose: MT8196 OVL1 clock provider, structurally mirroring OVL0 for a second overlay subsystem.
- Key symbols/config: `ovl10/11` gate banks with HWV mirrors and a large all-HWV `ovl1_clks[]` list; parents are all `disp`.
- Integration/deps/risks: platform-ID registered. This is mostly a duplicated hardware instance, so drift between OVL0 and OVL1 definitions is the main long-term review concern.
