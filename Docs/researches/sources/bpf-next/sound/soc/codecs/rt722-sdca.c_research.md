# Research: sources/bpf-next/sound/soc/codecs/rt722-sdca.c

Source group: `group-004318-79007a7f543a`
Grouped report: `Docs/researches/groups/group-004318-79007a7f543a_research.md`

## `sources/bpf-next/sound/soc/codecs/rt722-sdca.c`
- Purpose: main RT722 SDCA codec implementation for headphone, speaker, headset mic, and DMIC paths, plus jack/button handling and first-attach vendor initialization.
- Important symbols: `RT722_NID_ADDR()` and `rt722_sdca_index_{read,write,update_bits}()` provide vendor-indexed access; `rt722_sdca_button_detect()` and `rt722_sdca_headset_detect()` implement HID/jack state decoding; `rt722_sdca_dmic_preset()`, `rt722_sdca_amp_preset()`, and `rt722_sdca_jack_preset()` gate initialization on `FUNCTION_NEEDS_INITIALIZATION`; `rt722_pde_transition_delay()` polls `ACTUAL_POWER_STATE` after DAPM power-state requests.
- Configuration/data model: controls mirror RT721 conceptually but use local helper macros; DAPM routes AIF1 to HP/headset mic, AIF2 to speaker, and AIF3 to DMIC capture; `pcm_hw_params()` selects ports `1/2/3/6` and supports `44.1/48/96/192 kHz`.
- Dependencies: `rt722-sdca.h`, ALSA ASoC, SoundWire stream APIs, regmap, runtime PM.
- Integration role: `rt722_sdca_init()` allocates state, initializes work/mutexes, and registers the component/DAIs; `rt722_sdca_io_init()` reads `hw_vid`, enables PM on first attach, runs function-specific presets, and marks the cache dirty on later reattach.
- Risks: preset/calibration code is lengthy and mostly unchecked for write failures; `rt722_pde_transition_delay()` can busy-wait for up to about 1 second per transition; control behavior again depends on `strstr()` of control names for gain-mode selection. The header declares `rt722_sdca_jack_detect()` but no implementation is visible here.
- Study notes: RT722 adds function-status-based lazy initialization and hardware-version branching (`RT722_VA`/`RT722_VB`), so behavior depends not just on first attach but on function status bits reported by hardware.
