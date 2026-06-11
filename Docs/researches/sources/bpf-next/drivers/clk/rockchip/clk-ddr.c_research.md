# Research: sources/bpf-next/drivers/clk/rockchip/clk-ddr.c

Source group: `group-001165-265a2ced814e`
Grouped report: `Docs/researches/groups/group-001165-265a2ced814e_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-ddr.c`
- Purpose: DDR clock wrapper whose rate operations are delegated to Rockchip firmware via SIP/SMC calls.
- Important symbols: `struct rockchip_ddrclk`; SIP-backed ops `rockchip_ddrclk_sip_set_rate()`, `rockchip_ddrclk_sip_recalc_rate()`, `rockchip_ddrclk_sip_determine_rate()`; registration entrypoint `rockchip_clk_register_ddrclk()`.
- Dependencies/config: ARM SMCCC, Rockchip SIP interface constants from `soc/rockchip/rockchip_sip.h`, CCF, and optional mux register fields for `get_parent()`.
- Integration role: abstracts firmware-owned DRAM frequency changes as a clock provider, while still participating in the CCF.
- Risks: only `ROCKCHIP_DDRCLK_SIP` is supported; all rate changes trust secure firmware return values. The `div_shift`/`div_width` fields are stored but unused in this file.
- Study notes: this is a control-plane clock, not a pure MMIO clock; actual rate rounding and switching live behind SMC calls.
