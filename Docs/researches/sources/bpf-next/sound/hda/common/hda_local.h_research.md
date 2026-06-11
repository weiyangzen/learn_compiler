# Research: sources/bpf-next/sound/hda/common/hda_local.h

Source group: `group-004225-1708fd4c377c`
Grouped report: `Docs/researches/groups/group-004225-1708fd4c377c_research.md`

## `sources/bpf-next/sound/hda/common/hda_local.h`
Large internal helper header for common codec-side code. It defines control-construction macros, PCM/SPDIF/mux/fixup data structures, power helpers, widget/pin helpers, and many internal function prototypes.

Important symbols and configuration:
- Mixer/control macro family `HDA_CODEC_VOLUME*`, `HDA_CODEC_MUTE*`, `HDA_COMPOSE_AMP_VAL*` encodes NID/channel/index/direction into `private_value`.
- `struct hda_multi_out` models analog and digital output topology, SPDIF sharing, follower digital outputs, and cached PCM capability intersections.
- Fixup framework types include `struct hda_fixup`, `struct hda_quirk`, `struct snd_hda_pin_quirk`, and action/type enums such as `HDA_FIXUP_ACT_INIT`.
- Pin and widget helpers: `get_wcaps()`, `get_wcaps_type()`, `snd_hda_query_pin_caps()`, `snd_hda_set_pin_ctl[_cache]()`, `snd_hda_correct_pin_ctl()`, `snd_hda_codec_[get|set]_pin_target()`.
- Power/loopback helpers include `struct hda_amp_list`, `struct hda_loopback_check`, `snd_hda_check_amp_list_power()`, and `snd_hda_codec_eapd_power_filter()`.

Dependencies and integration:
- This is the common internal interface used by nearly every file in the subset.
- It binds generic ALSA/HDA APIs to common-code conventions and exposes prototypes implemented across `codec.c`, `jack.c`, `proc.c`, and optional feature files.

Risks and study notes:
- Many helpers encode semantics into bit-packed integers and macros; tracing a control often starts with decoding `private_value` using the `get_amp_*` macros here.
- Because this is an internal umbrella header, behavior is scattered; it is best read alongside the implementation files that realize each prototype cluster.
