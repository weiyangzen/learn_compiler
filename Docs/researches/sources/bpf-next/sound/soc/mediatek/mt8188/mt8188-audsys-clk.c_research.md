# Research: sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-audsys-clk.c

Source group: `group-004368-51eae34d2f80`
Grouped report: `Docs/researches/groups/group-004368-51eae34d2f80_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-audsys-clk.c`
- Purpose: registers audsys-local gate clocks backed directly by AFE MMIO, then publishes them through `clkdev` so later `devm_clk_get()` calls can resolve names like `"aud_afe"` or `"aud_memif_ul1"`.
- Important symbols: `struct afe_gate` describes one gate register/bit/parent tuple; `aud_clks[]` enumerates all registered gates across `AUDIO_TOP_CON0/1/3/4/5/6`; `mt8188_audsys_clk_register()` is the public entry point; `mt8188_audsys_clk_unregister()` tears them down through a devm action.
- Dependencies: Linux clock provider core (`clk_register_gate`, `clk_unregister_gate`, `clkdev_add`, `clkdev_drop`) plus MT8188 register IDs and audsys clock IDs.
- Integration role: invoked early by `mt8188_afe_init_clock()` so the main clock-init path can immediately resolve these locally registered gates by name.
- Risks: failed `clk_register_gate()` calls are logged and skipped rather than failing probe, so later code may discover missing clocks only indirectly. The ID/order contract between `aud_clks[]` and `CLK_AUD_*` is fully manual.
- Study notes: parent names here must match the parent clock names exposed elsewhere in the tree; this file only creates leaf gate clocks, not PLLs or top muxes/dividers.
