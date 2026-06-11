# Research: sources/bpf-next/sound/soc/codecs/rt1316-sdw.c

Source group: `group-004304-856d44068a04`
Grouped report: `Docs/researches/groups/group-004304-856d44068a04_research.md`

## `sources/bpf-next/sound/soc/codecs/rt1316-sdw.c`
- Purpose: SDCA-over-SoundWire driver for RT1316 smart amp with playback on `DP1` and capture/IV-sense feedback on `DP2`.
- Important symbols/config: `rt1316_reg_defaults[]` and `rt1316_blind_write[]` establish the SDCA/device baseline; `rt1316_read_prop()` exposes one sink and one source port; DAPM events `rt1316_classd_event()` and `rt1316_pde24_event()` drive SDCA power-state controls for output and sensing paths.
- Dependencies/integration: depends on SDCA control-address macros from `rt1316-sdw.h`, ALSA SoC DAPM/control APIs, SDW stream APIs, runtime PM, and optional device properties for `realtek,bq-params`.
- Risks: `rt1316_sdw_parse_dt()` has the same raw-byte/triples assumption as RT1308; init and power sequencing are mostly blind writes without status polling; no explicit `bus_config()` hook means audio-rate-sensitive programming is limited to stream add/remove and control-space defaults.
- Study notes: compared with RT1308 SDW, this driver is more SDCA-centric: mute/power/sample-path behavior is expressed through `SDW_SDCA_CTL(...)` controls rather than vendor windowed registers.
