# Research: sources/bpf-next/drivers/clk/qcom/lcc-ipq806x.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/lcc-ipq806x.c`
- Purpose: LPASS/LCC clock-controller driver for IPQ806x, mainly audio interface clocks plus PLL4 and a PCM reset.
- Important symbols: `pll4`/`pll4_config` define the primary audio PLL; `mi2s_osr_src`, `pcm_src`, `spdif_src`, and `ahbix_clk` are the main rate generators with large frequency tables; `lcc_ipq806x_clks[]` exports the binding ABI.
- Dependencies: classic QCOM CC framework with regmap, PLL/RCG/branch/divider/mux helpers, and `qcom,lcc-ipq806x.h` binding IDs.
- Integration role: probe maps the block, configures PLL4 only if the bootloader has not already enabled it (`reg 0x0` zero check), writes `0xc4 = 0x1` to select PLL4 on the LPASS primary PLL mux, then registers clocks/resets.
- Risks: many audio rates rely on exact M/N and pre-divider programming; the bootloader-detection heuristic is minimal; direct magic write to `0xc4` is undocumented here and must match hardware expectations.
- Study notes: this file shows the older `struct clk_rcg` style with explicit `ns/md/mn/p/s` fields rather than the newer `clk_rcg2` used on recent SoCs.
