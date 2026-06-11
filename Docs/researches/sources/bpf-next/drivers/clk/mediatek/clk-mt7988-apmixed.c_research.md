# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7988-apmixed.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7988-apmixed.c`
- Purpose: MT7988 PLL/root clock provider with richer PLL metadata, including PCW change register/bit and tuner controls.
- Important symbols/config: Local `PLL()` macro fills `.pcw_chg_reg`, `.pcw_chg_bit`, tuner fields, and uses explicit reset-bar bit numbers; `plls[]` includes network, MM, APLL2, CPU, USXGMII, and MSDC PLLs.
- Dependencies/integration: Probe checks `mtk_clk_register_plls()` return value before adding the provider and unregisters on failure, which is stricter than some older files.
- Risks: Hardware programming details are more complex here; wrong `pcw_chg` or tuner metadata would affect dynamic reprogramming, not just initial registration.
- Study notes: This is the most detailed PLL description style in the set and likely reflects newer common-clock capabilities.
