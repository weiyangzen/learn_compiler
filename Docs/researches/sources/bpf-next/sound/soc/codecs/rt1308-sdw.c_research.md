# Research: sources/bpf-next/sound/soc/codecs/rt1308-sdw.c

Source group: `group-004304-856d44068a04`
Grouped report: `Docs/researches/groups/group-004304-856d44068a04_research.md`

## `sources/bpf-next/sound/soc/codecs/rt1308-sdw.c`
- Purpose: SoundWire ASoC codec driver for RT1308 speaker amp; owns SDW enumeration, regmap-backed init, DAPM graph, and SDW stream hookup for playback-only `DP1`.
- Important symbols/config: `rt1308_sdw_regmap` uses 32-bit register addresses, 8-bit values, `REGCACHE_MAPLE`; `rt1308_io_init()` performs first attach init and version-dependent writes; `rt1308_clock_config()` maps `curr_dr_freq >> 1` to device clock selectors at `0xe0/0xf0`; `rt1308_sdw_hw_params()` adds port 1 to the SDW stream and optionally applies TDM slot masks.
- Dependencies/integration: depends on ALSA SoC, SoundWire slave ops, runtime PM, regcache, and constants/defaults from `rt1308.h` and `rt1308-sdw.h`; registered through `module_sdw_driver`, with component probe reapplying optional board `realtek,bq-params`.
- Risks: initialization is mostly blind hard-coded writes with almost no return-value checking; `bq_params_cnt` is treated as raw byte count and `rt1308_apply_bq_params()` assumes triples `(reg_lo, reg_hi, data)` with no divisibility validation; resume only syncs `0xc000..0xcfff`, so correctness depends on all mutable state living there after first init.
- Study notes: calibration handling is split between power event (`rt1308_classd_event()`) and explicit efuse reads in `rt1308_apply_calib_params()`; attach/unattach transitions are driven by `update_status()`, not probe, which is typical for SDW slave drivers.
