# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7981-topckgen.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7981-topckgen.c`
- Purpose: MT7981 top clock generator defining a large factor tree, mux fabric, and an audio divider composite.
- Important symbols/config: `top_divs[]` is the main derived-frequency catalog; `top_muxes[]` use `MUX_GATE_CLR_SET_UPD` and mark several clocks critical (`csw_f26m_sel`, `dramc_sel`, `dramc_md32_sel`, `sysaxi_sel`, `sysapb_sel`, `sgm_reg_sel`); `top_aud_divs[]` adds `aud_i2s_m`.
- Dependencies/integration: Provided via `topck_desc` with shared spinlock. Many downstream drivers consume exact names from this file.
- Risks: This topology is dense and purely name-linked; clock consumers in infracfg/eth assume exact symbol naming. Some muxes disable rate propagation while others do not, so parent-rate effects are not uniform.
- Study notes: For MT7981, this is the file to study before reading infracfg or eth because almost every parent name originates here.
