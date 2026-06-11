# Research: sources/bpf-next/sound/ppc/tumbler.c

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/ppc/tumbler.c`
Purpose: low-level ALSA mixer/control driver for PowerMac Tumbler/TAS3001c and Snapper/TAS3004 audio codecs, combining I2C codec programming with PowerMac GPIO mute/detect/reset handling.

- Important symbols: `struct pmac_tumbler` stores codec state, GPIO descriptors, saved suspend state, DRC/capture config; `tumbler_init_client()` and `snapper_init_client()` program codec startup registers; `tumbler_set_master_volume()`, `tumbler_set_drc()`, `snapper_set_drc()`, `tumbler_set_mono_volume()`, and `snapper_set_mix_vol()` translate ALSA controls into codec register writes.
- ALSA integration: `snd_kcontrol_new` arrays `tumbler_mixers[]` and `snapper_mixers[]` define mixer surface; `snd_pmac_tumbler_init()` allocates state, discovers OF/I2C/GPIO resources, registers controls, wires suspend/resume and optional automute callbacks/IRQs.
- Platform dependencies: PowerMac-specific helpers (`pmac_call_feature`, `snd_pmac_keywest_*`, OF node scanning, `irq_of_parse_and_map`), TAS register layout constants, and `tumbler_volume.h` lookup tables.
- Risks: global `device_change`/`device_change_chip` imply singleton behavior rather than per-device work state; many setter paths ignore I2C write failures after state mutation; GPIO polarity derivation contains device-tree fallback “crude hacks”; suspend/resume correctness depends on replaying shadow state in the right order.
- Study notes: follow the control path from ALSA `put` callbacks to I2C block writes; automute logic is centered in `device_change_handler()` and mutates mute GPIOs, DRC, and master volume after headphone/lineout detect changes.
