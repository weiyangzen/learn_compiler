# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7986-topckgen.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7986-topckgen.c`
- Purpose: MT7986 top clock generator defining fixed roots, factor tree, and major muxes.
- Important symbols/config: `top_fixed_clks[]` introduces `top_xtal` and `top_jtag`; `top_divs[]` derive MPLL/MMPLL/NET/WEDMCU/APLL clocks; `top_muxes[]` define NFI/SPI/UART/PWM/I2C/eMMC/system/network/audio/USB selections, marking several clocks critical.
- Dependencies/integration: Served through `topck_desc` with `mt7986_clk_lock`; downstream infracfg/eth drivers rely on these names.
- Risks: Some mux parent arrays contain both raw PLL names and factored names; choosing the wrong abstraction level during modification can create duplicate or inconsistent rates.
- Study notes: This is the authoritative naming source for MT7986 “*_sel” clocks referenced by the other MT7986 files.
