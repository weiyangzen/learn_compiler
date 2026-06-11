# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-misc-control.c

Source group: `group-004367-803f16894ffb`
Grouped report: `Docs/researches/groups/group-004367-803f16894ffb_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-misc-control.c`
- Purpose: adds debug/user controls for the on-chip sine generator.
- Important symbols: enum tables `mt8186_sgen_mode_str`, `mt8186_sgen_rate_str`, `mt8186_sgen_amp_str`; setters `mt8186_sgen_set()`, `mt8186_sgen_rate_set()`, `mt8186_sgen_amplitude_set()`; `mt8186_add_misc_control()` publishes the controls.
- Dependencies: ALSA SOC control APIs, `regmap`, common AFE FE/platform headers, `mt8186-afe-common.h` for `struct mt8186_afe_private`.
- Integration role: exposes component-level controls such as `Audio_SineGen_Switch`, `Audio_SineGen_SampleRate`, and `Audio_SineGen_Amplitude`, plus mute/frequency-divider knobs, for bring-up or diagnostic audio injection.
- Risks: control getters return cached software state, not register reads; `mt8186_sgen_mode_idx` contains `-1` entries that act as disable paths, so table correctness is critical; unsupported “OFF” behavior is encoded by magic constants written to `AFE_SINEGEN_CON2`.
- Study notes: enabling the sine generator asserts `DAC_EN`; disabling it clears `DAC_EN` and forces the loopback-mode field to `0x3f`.
