# Research: sources/bpf-next/sound/pci/ice1712/wtm.c

Source group: `group-004250-37ea6782437d`
Grouped report: `Docs/researches/groups/group-004250-37ea6782437d_research.md`

## `sources/bpf-next/sound/pci/ice1712/wtm.c`
- Board-specific support for the Ego Sys/ESI Waveterminal 192M using two STAC9460-family codecs on I2C. It provides raw register accessors, custom ALSA controls for DAC/ADC gain/mute and mic/line selection, and `stac9460_set_rate_val()` which changes codec master-clocking while atomically muting/unmuting outputs under `mute_mutex`.
- Integration is via `wtm_init()`, `wtm_add_controls()`, embedded EEPROM data, and `snd_vt1724_wtm_cards[]`. Risks/study notes: the second-half `change_mask` handling in `stac9460_dac_mute_all()` appears inconsistent (`id` vs `id + 7` bits), which can break mute-state restoration across the second codec; some multi-channel `put` callbacks return only the last channel’s change state.
