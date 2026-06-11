# Research: sources/bpf-next/sound/soc/renesas/rcar/adg.c

Source group: `group-004380-aeb4cb305e74`
Grouped report: `Docs/researches/groups/group-004380-aeb4cb305e74_research.md`

## `sources/bpf-next/sound/soc/renesas/rcar/adg.c`
- Purpose: ADG clock/orchestration layer for R-Car sound; owns input clocks, derived BRGA/BRGB rates, exported clockouts, and timing-selection programming used by SSI/SRC/CMD paths.
- Important symbols/config: `struct rsnd_adg`; `rsnd_adg_calculate_brgx()` encodes divider fields; `rsnd_adg_get_timesel_ratio()` / `__rsnd_adg_get_timesel_ratio()` choose best source/divider for rate conversion; `rsnd_adg_ssi_clk_try_start()` switches `BRGCKR`/`AUDIO_CLK_SEL`; DT-facing clock names differ by generation (`clkin_name_gen2/gen4`, `clkout_name_gen2`), `clock-frequency` and `#clock-cells` drive clkout registration.
- Dependencies/integration/risks: depends on Linux clk framework, OF clock provider APIs, and register helpers from `gen.c`; called from `ssi.c`, `src.c`, `cmd.c`, and `core.c` probe/suspend paths. Risk areas: approximate `CLKI` fallback, SSI8/SSI9 special cases, a suspicious write in `rsnd_adg_ssi_clk_try_start()` using `adg->ckr` instead of newly computed `ckr`, and heavy reliance on DT clock topology being sane.
