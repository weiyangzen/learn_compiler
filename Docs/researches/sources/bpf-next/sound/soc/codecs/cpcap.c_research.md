# Research: sources/bpf-next/sound/soc/codecs/cpcap.c

Source group: `group-004274-7ac02a08c3a5`
Grouped report: `Docs/researches/groups/group-004274-7ac02a08c3a5_research.md`

## `sources/bpf-next/sound/soc/codecs/cpcap.c`
- Purpose: full ASoC codec driver for Motorola CPCAP audio, covering register defaults, DAPM topology, HiFi/voice DAIs, jack detection, and voice-call-specific routing.
- Important symbols/configuration: extensive `CPCAP_BIT_*` register bit map; `struct cpcap_audio` stores component/regmap/vendor/clock/regulator/jack state; `cpcap_default_regs[]` seeds hardware; custom mux handlers (`cpcap_output_mux_*`, `cpcap_input_*_mux_*`) encode unusual multi-register routing semantics; `cpcap_st_workaround()` applies ST-vendor-specific test-register sequencing around DAC/PGA power-up.
- Dependencies: Linux regmap/regulator/IRQ/platform APIs, Motorola CPCAP MFD register definitions, ALSA SoC controls/DAPM/jack APIs, and external CPCAP helpers like `cpcap_get_vendor()`.
- Integration role: registers `cpcap-codec` as a component under the parent MFD child node `audio-codec`; exposes two DAIs (`cpcap-hifi`, `cpcap-voice`), a large DAPM graph for playback/capture routing, and threaded IRQ-based headset/PTT reporting.
- Risks: `cpcap_default_regs[]` contains `CPCAP_REG_CC` twice; both `*_set_dai_fmt()` paths compute inversion then unconditionally flip the clock-invert bit, so final polarity is non-obvious and worth auditing; `cpcap_voice_set_tdm_slot()` infers “voice call” from a narrow `(tx_mask==0 && rx_mask==1 && slot_width==8)` heuristic; IRQ handlers ignore several regmap/regulator return values during hotplug transitions.
- Study notes: the file is best read in layers: defaults/reset, custom mux logic, DAPM widgets/routes, then DAI ops and jack IRQ flows. The comments around output muxes explain a key hardware quirk: register layout looks mixer-like but behaves as a mux.
