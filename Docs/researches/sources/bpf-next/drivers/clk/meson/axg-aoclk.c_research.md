# Research: sources/bpf-next/drivers/clk/meson/axg-aoclk.c

Source group: `group-001112-00fdba09dfee`
Grouped report: `Docs/researches/groups/group-001112-00fdba09dfee_research.md`

## `sources/bpf-next/drivers/clk/meson/axg-aoclk.c`
- Purpose: Always-on clock controller for Meson AXG, including AO peripheral gates, 32k clock generation, SARADC clocking, and AO reset metadata.
- Important symbols: `AXG_AO_GATE` macro for pclk gates; 32k chain `axg_ao_cts_oscin -> axg_ao_32k_pre -> axg_ao_32k_div -> axg_ao_32k_sel -> axg_ao_32k`; SARADC mux/div/gate; `axg_ao_reset[]`; provider data `axg_ao_clkc_data`.
- Dependencies: Meson AO helpers from `meson-aoclk.h`, `clk-regmap`, `clk-dualdiv`, DT bindings for AO clocks/resets.
- Integration role: `meson_aoclkc_probe` consumes the static descriptor and also exposes reset lines for AO devices.
- Risks: many AO gates are `CLK_IGNORE_UNUSED`, again reflecting firmware legacy. `axg_ao_clk81` intentionally preserves a historical global clock name for PWM compatibility, which is called out in comments as technical debt.
- Study notes: this file is a compact example of Meson AO-provider structure, with both clocks and resets in one descriptor.
