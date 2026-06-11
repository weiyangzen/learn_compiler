# Research: sources/bpf-next/sound/hda/common/beep.c

Source group: `group-004224-8271e444654e`
Grouped report: `Docs/researches/groups/group-004224-8271e444654e_research.md`

## `sources/bpf-next/sound/hda/common/beep.c`
- Purpose: shared digital PC-beep implementation for HDA codecs, exposed through the Linux input layer and optional mixer callbacks.
- Important symbols: `generate_tone()` programs `AC_VERB_SET_BEEP_CONTROL` with power sequencing around playback. `snd_hda_beep_event()` converts `SND_BELL`/`SND_TONE` input events into tone parameters and schedules work. `snd_hda_attach_beep_device()` allocates/registers the input device and binds it to `codec->beep`.
- Tone math: two tone encodings are supported. `beep_linear_tone()` handles IDT/STAC’s non-standard linear mapping; `beep_standard_tone()` handles standard HDA beep widgets. Vendor drivers select this via `codec->beep->linear_tone`.
- Integration role: controlled by `CONFIG_SND_HDA_INPUT_BEEP`; vendor drivers can attach beep widgets, expose beep mixer controls, and use `snd_hda_enable_beep_device()` plus the special get/put callbacks `snd_hda_mixer_amp_switch_get_beep()` / `put_beep()`.
- Power/runtime behavior: beep playback is workqueue-based and tied into codec PM via `snd_hda_power_up/down` and optional `keep_power_at_enable`. `beep_just_power_on` suppresses direct verb writes for codecs where “power-on implies beep enable”.
- Risks/study notes: userspace-visible behavior depends on both Kconfig and per-codec hints (`beep`, `beep_mode`). Beep controls may proxy mute state when the underlying amp lacks a real mute bit, so mixer semantics are not purely hardware-reflective.
