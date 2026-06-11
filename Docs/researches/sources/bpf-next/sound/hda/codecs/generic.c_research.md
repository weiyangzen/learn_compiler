# Research: sources/bpf-next/sound/hda/codecs/generic.c

Source group: `group-004220-05e9ef0dce93`
Grouped report: `Docs/researches/groups/group-004220-05e9ef0dce93_research.md`

## `sources/bpf-next/sound/hda/codecs/generic.c`
- Purpose: core “generic HD-audio codec parser” for analog/digital HDA codecs. It turns BIOS pin config plus codec graph topology into `nid_path` routes, mixer controls, jack-detect behavior, power-management policy, and PCM descriptors.
- Important symbols:
  `snd_hda_gen_spec_init()`, `snd_hda_gen_parse_auto_config()`, `snd_hda_gen_build_controls()`, `snd_hda_gen_build_pcms()`, `snd_hda_gen_init()`, `snd_hda_gen_remove()`, `snd_hda_gen_stream_pm()`, `snd_hda_gen_shutup_speakers()`.
  Internal heavy lifters are path discovery/manipulation (`snd_hda_add_new_path()`, `snd_hda_activate_path()`, `fill_and_eval_dacs()`, `parse_output_paths()`), control synthesis (`add_control*()`, `create_*_ctls()`), and policy hooks for automute/automic/power.
- Configuration/state model: `parse_user_hints()` maps firmware/user hints into `hda_codec` and `hda_gen_spec` flags such as `auto_mute_via_amp`, `indep_hp`, `power_down_unused`, `add_jack_modes`, `multi_cap_vol`, `inv_dmic_split`, and `mixer_nid`. The rest of the file branches heavily on those flags.
- Dependencies: uses ALSA HDA core graph queries (`snd_hda_get_conn_list`, `get_wcaps`, `query_amp_caps`), jack framework (`snd_hda_jack_detect_enable_callback`), beep support, LED classdev support, vmaster helpers, and PCM helpers such as `snd_hda_multi_out_*`.
- Integration role: this is effectively the common implementation behind “auto-parser” codec drivers. `snd_hda_gen_probe()` allocates `hda_gen_spec`, parses pin defcfg, and installs `generic_codec_ops`; many exported helpers are meant to be reused by vendor-specific codec drivers.
- Risks:
  path indices are 1-based and invalidated by zeroing structs, so stale `path_idx` consumers are easy to get wrong;
  route selection mixes graph search, heuristic “badness” scoring, and shared-DAC fallback, so behavior depends on subtle ordering;
  automute/power-save code mutates cached pinctl/amp state from multiple paths and callbacks, making regressions likely around shared widgets;
  capture handling has several mutually exclusive modes (`dyn_adc_switch`, `auto_mic`, `multi_cap_vol`, HP/mic sharing) that are hard to reason about locally.
- Study notes: read in this order: `hda_gen_spec_init()`/`generic.h` data structures, path parsing (`__parse_nid_path` onward), output assignment (`fill_and_eval_dacs()` / `parse_output_paths()`), control creation, input/capture parsing, then runtime flows (`snd_hda_gen_init()`, jack callbacks, PCM ops). The file is a state machine more than an algorithmic module.
