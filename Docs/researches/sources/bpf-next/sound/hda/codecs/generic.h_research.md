# Research: sources/bpf-next/sound/hda/codecs/generic.h

Source group: `group-004220-05e9ef0dce93`
Grouped report: `Docs/researches/groups/group-004220-05e9ef0dce93_research.md`

## `sources/bpf-next/sound/hda/codecs/generic.h`
- Purpose: public/internal contract for the generic HDA auto-parser. It defines route structures, parser state, flags, hooks, and exported helper prototypes used by `generic.c` and vendor codecs.
- Important symbols:
  `struct nid_path` is the central route representation with `path[]`, `idx[]`, `multi[]`, `ctls[]`, and runtime flags (`active`, `pin_enabled`, `pin_fixed`, `stream_enabled`).
  `struct hda_gen_spec` is the large per-codec state object holding DAC/ADC tables, parsed paths, controls, automute/automic state, multi-io config, hooks, and LED integration.
- Configuration details: many single-bit fields in `hda_gen_spec` are parser policy switches, split into “set before parse” behavior flags (`suppress_auto_mute`, `no_multi_io`, `indep_hp`, `add_jack_modes`, `power_down_unused`) and runtime state (`auto_mic`, `dyn_adc_switch`, `indep_hp_enabled`, `have_aamix_ctl`).
- Dependencies: includes `linux/leds.h` and `hda_auto_parser.h`; relies on ALSA HDA core types such as `hda_nid_t`, `struct hda_multi_out`, `struct hda_pcm_stream`, `struct hda_input_mux`, `struct snd_array`, `struct hda_vmaster_mute_hook`.
- Integration role: this header exposes the reusable generic parser API (`snd_hda_gen_parse_auto_config`, `snd_hda_gen_build_controls`, `snd_hda_gen_build_pcms`, automute helpers, power helpers, LED helpers) for other codec implementations.
- Risks:
  `struct hda_gen_spec` is very dense and mixes parse-time config, runtime state, callbacks, and UI objects, so invariant boundaries are weak;
  fixed-size arrays (`all_dacs[16]`, `multi_io[4]`, path index grids) mean behavior depends on HDA topology fitting historical assumptions;
  many flags are interdependent but undocumented beyond short comments.
- Study notes: pair this header with `generic.c`; most comments here are the best map to what the C code is trying to maintain.
