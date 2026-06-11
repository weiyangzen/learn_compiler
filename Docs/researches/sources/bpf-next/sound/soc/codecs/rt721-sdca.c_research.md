# Research: sources/bpf-next/sound/soc/codecs/rt721-sdca.c

Source group: `group-004318-79007a7f543a`
Grouped report: `Docs/researches/groups/group-004318-79007a7f543a_research.md`

## `sources/bpf-next/sound/soc/codecs/rt721-sdca.c`
- Purpose: main RT721 SDCA codec driver implementing playback/capture controls, jack/button handling, DAPM power sequencing, stream setup, and first-attach preset programming.
- Important symbols: delayed-work handlers `rt721_sdca_jack_detect_handler()` and `rt721_sdca_btn_check_handler()` report headset/button events; preset helpers `rt721_sdca_dmic_preset()`, `rt721_sdca_amp_preset()`, and `rt721_sdca_jack_preset()` issue vendor MBQ tuning; `rt721_sdca_set_gain_*()` and `rt721_sdca_dmic_set_gain_*()` translate ALSA values into SDCA/MBQ gain encodings; `rt721_sdca_set_fu1e_capture_ctl()` and `rt721_sdca_set_fu0f_capture_ctl()` merge DAPM mute with mixer mute.
- Configuration/data model: DAPM exposes headphone, speaker, headset mic, and 4-channel DMIC paths; AIF1 is bidirectional for HP/headset mic, AIF2 is speaker playback, AIF3 is DMIC capture; `pcm_hw_params()` maps those to SoundWire ports `1/2/3/6` and programs SDCA sample-frequency entities.
- Dependencies: `rt721-sdca.h`, `rt-sdw-common.h` helpers/macros, SoundWire stream APIs, ASoC controls/DAPM, regmap, runtime PM.
- Integration role: `rt721_sdca_init()` allocates state, initializes mutexes/workqueues, seeds mute defaults, and registers the component/DAIs; `rt721_sdca_io_init()` enables PM on first attach, runs all presets, and marks caches dirty on later reattach.
- Risks: many preset register writes do not check errors; several behaviors key off `strstr()` on control names (`FU1E Capture Volume`, `FU0F Capture Volume`, mux names), which is fragile under renaming; button recheck work can keep rescheduling while a button remains asserted.
- Study notes: this file cleanly separates standard SDCA control writes (`regmap`) from private 16-bit tuning writes (`mbq_regmap`); understanding that split is essential before changing controls or init sequences.
