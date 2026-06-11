# Research: sources/bpf-next/sound/hda/codecs/analog.c

Source group: `group-004218-dabb52ca9fbf`
Grouped report: `Docs/researches/groups/group-004218-dabb52ca9fbf_research.md`

## `sources/bpf-next/sound/hda/codecs/analog.c`
Purpose: HDA codec driver for several Analog Devices codecs (`AD1882`, `AD1884`, `AD1981`, `AD1983`, `AD1986A`, `AD1988` family). It layers codec-specific quirks and routing on top of the generic HDA parser/runtime.

Important symbols/configuration:
- `struct ad198x_spec`: private driver state embedding `struct hda_gen_spec` plus SPDIF mux state (`smux_paths`, `cur_smux`, `num_smux_conns`), EAPD target (`eapd_nid`), beep amp, and GPIO latch.
- `CONFIG_SND_HDA_INPUT_BEEP`: gates extra beep mixer controls and `set_beep_amp()` behavior.
- `ad198x_parse_auto_config()`: central parser setup; sets `spdif_status_reset`, `no_trigger_sense`, `no_sticky_stream`, optional independent HP, then runs `snd_hda_parse_pin_defcfg()` and `snd_hda_gen_parse_auto_config()`.
- Probe split by model: `ad1882_probe`, `ad1884_probe`, `ad1981_probe`, `ad1983_probe`, `ad1986a_probe`, `ad1988_probe`; each seeds `gen` fields, applies fixups, then uses auto-parser.
- Fixup tables (`ad1986a_fixups`, `ad1981_fixups`, `ad1884_fixups`) and quirk/model tables drive board-specific pin overrides, EAPD polarity, GPIO behavior, mixer limits, and COEF init verbs.
- SPDIF source mux logic exists in two forms:
  - `ad1983_add_spdif_mux_ctl()` uses hardware connection select on digital out.
  - `ad1988_add_spdif_mux_ctl()` fabricates `nid_path` entries and toggles them in `ad1988_auto_smux_enum_put()`.

Dependencies:
- Relies heavily on generic HDA helpers from `hda_local.h`, `hda_auto_parser.h`, `hda_jack.h`, and `generic.h`: fixup framework, auto pin parsing, path activation, unsolicited jack handling, PCM/control builders, and power management.
- ABI-facing device matching is via `snd_hda_id_analog[]` and `module_hda_codec_driver()`.

Integration role:
- Provides the model-specific `hda_codec_ops` (`ad_codec_ops`) used by the HDA core. Most lifecycle is delegated to generic code (`snd_hda_gen_*`), while this file supplies codec identification, pre-parse setup, suspend/EAPD handling, and board quirks that generic parsing cannot infer.

Risks:
- Behavior is highly quirk-driven; wrong SSID/vendor mapping can break jack detect, mute/EAPD polarity, GPIO amplifier control, or pin topology.
- Several paths encode hardware workarounds rather than abstract policy, e.g. `AD1986A` `no_share_stream`, fake SPDIF paths for `AD1988`, and hardcoded EAPD pin pairs in `ad198x_power_eapd()`.
- Fixup ordering matters (`PRE_PROBE`, `PROBE`, `INIT`); regressions can appear if a later generic parse depends on earlier quirk mutations.
- `ad1988` SPDIF mux path switching uses `control_mutex` and cached synthetic path indices; fragile if path bookkeeping changes.

Study notes:
- The file is a good example of the Linux HDA pattern: generic parser first, codec-local fixups around it.
- Follow the lifecycle: `ad_codec_probe()` -> model probe -> `snd_hda_apply_fixup(PRE_PROBE)` -> auto-parse -> optional extra controls -> `PROBE` fixup -> runtime `init/build_controls/suspend`.
- For board behavior, the highest-signal areas are the fixup tables and the vmaster hooks (`ad_vmaster_eapd_hook`, `ad1884_vmaster_hp_gpio_hook`).
