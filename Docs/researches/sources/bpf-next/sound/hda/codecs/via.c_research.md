# Research: sources/bpf-next/sound/hda/codecs/via.c

Source group: `group-004224-8271e444654e`
Grouped report: `Docs/researches/groups/group-004224-8271e444654e_research.md`

## `sources/bpf-next/sound/hda/codecs/via.c`
- Purpose: HDA codec driver for VIA VT17xx/18xx/20xx families. Like `sigmatel.c`, it delegates most graph building to the generic HDA layer but adds VIA-specific codec typing, init verbs, low-power control, and a few custom controls.
- Important symbols: `struct via_spec` extends `hda_gen_spec` with `codec_type`, digital-mic state, analog low-current mode, and VT1708 jack-poll bookkeeping. `get_codec_type()` classifies hardware from `vendor_id` and sometimes widget topology.
- Probe architecture: `via_probe()` creates `via_spec` via `via_new_spec()` and dispatches to per-family probe helpers (`probe_vt1708`, `probe_vt1702`, `probe_vt1718S`, `probe_vt2002P`, etc.). Most probes set `gen.mixer_nid`, apply codec-specific amp/pin overrides or verbs, then call `via_parse_auto_config()`.
- Runtime/power logic: `__analog_low_current_mode()` toggles vendor low-current modes based on loopback mute state and active streams; `via_playback_pcm_hook()`, `via_check_power_status()`, and `via_init()` keep this synchronized. VT1708 additionally uses delayed jack polling via `vt1708_update_hp_work()`.
- Custom controls/features: adds `Dynamic Power-Control`, VT1708 `Jack Detect`, VT1716S digital-mic and mono controls, and optional beep mixers through `auto_parse_beep()`. Some codecs get hidden routing fixes (`add_secret_dac_path()`, `fix_vt1802_connections()`).
- Dependencies/integration: built on `snd_hda_gen_*`, `snd_hda_parse_pin_defcfg()`, HDA hint APIs, and jack polling/workqueue support. `via_build_pcms()` adjusts exported PCM formats for VT1708 to avoid a known 24-bit playback issue.
- Risks/study notes: many behaviors are implemented through undocumented vendor verbs (`0xf70`, `0xf73`, `0xfb8`, etc.) and topology overrides, so regressions can be codec-family-specific. Power management intentionally disables widget PM by default after parsing for compatibility, which is easy to miss when debugging power behavior.
