# Research: sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-clk.c

Source group: `group-004371-27ea7cf99c5b`
Grouped report: `Docs/researches/groups/group-004371-27ea7cf99c5b_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-clk.c`
- Purpose is MT8192 audio clock orchestration: bootstraps clock handles, enables/disables top-level AFE clocks, configures APLL1/APLL2 paths, and manages per-port master clocks through `mt8192_mck_enable()`/`mt8192_mck_disable()`.
- Important symbols: `aud_clks[]` maps local clock IDs to DT/CCF names; `apll1_mux_setting()` and `apll2_mux_setting()` switch mux parents; `mt8192_get_apll_by_rate()` uses `rate % 8000` to choose 48k-family vs 44.1k-family PLLs; `mck_div[]` binds each MCK/BCK logical ID to mux/divider clocks.
- Dependencies are Linux CCF (`clk_prepare_enable`, `clk_set_parent`, `clk_set_rate`), regmap writes to APLL tuner and HD engine registers, and `mt8192_afe_private` from `mt8192-afe-common.h`.
- Integration role: every DAI that needs MCLK/BCLK/APLL routing depends on this file; runtime PM in `mt8192-afe-pcm.c` uses `mt8192_afe_enable_clock()` and `mt8192_afe_disable_clock()`, while I2S/TDM use the MCK helpers.
- Risks: error paths do not unwind already-enabled clocks, so partial failures can leak enable counts; `mt8192_init_clock()` tolerates missing clocks by storing `NULL`, but later paths dereference `afe_priv->clk[...]` without null checks; APLL enable helpers ignore the return value from `apll*_mux_setting()`.
- Study note: the `mck_div` struct still carries deprecated raw register fields that are unused here, showing an ongoing transition toward full CCF-based divider control.
