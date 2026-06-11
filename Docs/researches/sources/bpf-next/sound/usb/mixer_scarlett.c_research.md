# Research: sources/bpf-next/sound/usb/mixer_scarlett.c

Source group: `group-004407-2f0da547179c`
Grouped report: `Docs/researches/groups/group-004407-2f0da547179c_research.md`

## `sources/bpf-next/sound/usb/mixer_scarlett.c`
- Purpose: Focusrite Scarlett/Forte mixer implementation for older devices where generic UAC2 discovery is insufficient. It creates full ALSA-visible routing, gain, mute, clock, sync, and Forte input controls using Focusrite-specific control semantics.
- Important symbols: `struct scarlett_device_info` is the per-model declarative description; `struct scarlett_mixer_elem_enum_info` describes enum domains and dynamic naming offsets; `add_new_ctl()` is the generic allocator/registrar for Scarlett controls; `scarlett_controls_create_generic()` builds common controls from a `scarlett_device_info`; `snd_scarlett_controls_create()` and `snd_forte_controls_create()` are the public entrypoints.
- Configuration/model tables: `forte_info`, `s6i6_info`, `s8i6_info`, `s18i6_info`, `s18i8_info`, and `s18i20_info` define matrix dimensions, routing option spaces, output groups, and which extra controls exist. The code distinguishes normal Scarlett controls from Forte controls by using different USB request paths (`UAC2_CS_CUR` vs `UAC2_CS_MEM`-style handling).
- Dependencies: ALSA control/TLV APIs, USB audio v2, mixer/helper/power infrastructure, and the generic USB mixer accessors `snd_usb_get_cur_mix_value()` / `snd_usb_set_cur_mix_value()`.
- Integration role: `mixer_quirks.c` dispatches selected Focusrite device IDs here. The module then synthesizes ALSA controls for master/output mute and volume, per-output source routing, matrix input routing and gains, capture routing, clock source, sync meter, and Forte-specific source/HPF/48V/phase/pad/gain controls.
- Risks: model support is table-driven but still heavily magic-numbered (`wIndex`, `wValue`, offsets, mux sizes). Several comments mark paths as “untested”. `forte_get_ctl_value()` does not read hardware and instead returns cached/default values, so userspace can observe stale state after reconnect or out-of-band changes. The older Scarlett path also force-initializes sample rate to 48 kHz during control creation.
- Study notes: this file splits cleanly into two layers: generic kcontrol callback implementations and per-model descriptors. The descriptor tables are the main place to inspect when adding a new Scarlett variant.
