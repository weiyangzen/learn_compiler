# Research: sources/bpf-next/sound/soc/meson/axg-tdmout.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/meson/axg-tdmout.c`
Purpose: Amlogic AXG/G12A/SM1 TDM output formatter driver that exposes an ASoC component with DAPM muxing, gain controls, and formatter lifecycle hooks via `axg_tdm_formatter_probe`. Important symbols: register layout/macros for `TDMOUT_CTRL0/1`, recursive DAPM traversal helpers `axg_tdmout_get_be()` / `axg_tdmout_get_tdm_stream()`, `axg_tdmout_prepare()` for slot/sample/physical width programming, and SoC-specific `axg_tdmout_drv` / `g12a_tdmout_drv` / `sm1_tdmout_drv` quirks (`skew_offset`, input count, gain-enable bit location). Dependencies: `regmap`, ASoC DAPM/control APIs, and shared formatter helpers from `axg-tdm-formatter.h` including `axg_tdm_formatter_set_channel_masks()`, `axg_tdm_formatter_event`, and `axg_tdm_lrclk_invert()`. Integration role: this is the formatter block between upstream TDM inputs (`IN 0..4`) and downstream `OUT`, matched from DT compatible strings. Risks/study notes: only a small set of DAI formats and physical widths are accepted; unsupported formats fail at prepare time, and the recursive DAPM search assumes the backend DAI is reachable through connected sink paths.
