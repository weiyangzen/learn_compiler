# Research: sources/bpf-next/drivers/clk/mmp/clk-audio.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mmp/clk-audio.c`
- Purpose: platform driver for the MMP2 audio clock controller; exposes three consumer clocks (`SYSCLK`, `SSPA0`, `SSPA1`) via `of_clk_add_hw_provider`, plus an internal programmable `audio_pll`.
- Important symbols: register offsets `SSPA_AUD_CTRL`, `SSPA_AUD_PLL_CTRL0/1`; fixed tuning tables `predivs[]` and `postdivs[]`; `audio_pll_*` ops only accept rates representable by those tables. `register_clocks()` builds a chain of mux/divider/gate clocks using common clock framework helpers.
- Dependencies/integration: depends on firmware clock names `vctcxo`, `i2s0`, `i2s1`, DT compatible `"marvell,mmp2-audio-clock"`, runtime PM, and PM clock `"audio"`. Suspend/resume snapshots raw controller registers and restores them around `pm_clk_suspend/resume`.
- Risks/study notes: rate support is table-limited and `audio_pll_determine_rate()` rounds upward to the smallest supported rate not below the request, otherwise `0`; no explicit lock is wired into the mux/divider/gate instances despite `priv->lock` existing; register restore order on resume may matter for hardware bring-up.
