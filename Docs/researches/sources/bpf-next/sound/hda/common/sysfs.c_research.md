# Research: sources/bpf-next/sound/hda/common/sysfs.c

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/common/sysfs.c`
Purpose: exposes HD-audio codec state and limited mutation hooks through sysfs, plus a text patch parser when reconfiguration/patch loading is enabled.

Important symbols/configuration:
- Read-only accounting/info attrs: `power_on_acct`, `power_off_acct`, `vendor_id`, `subsystem_id`, `revision_id`, `afg`, `mfg`, `vendor_name`, `chip_name`, `modelname`, `init_pin_configs`, `driver_pin_configs`.
- Under `CONFIG_SND_HDA_RECONFIG`, write paths exist for IDs/names, `init_verbs`, `hints`, `user_pin_configs`, and action attrs `reconfig`/`clear`.
- Exported helpers: `snd_hda_get_hint`, `snd_hda_get_bool_hint`, `snd_hda_get_int_hint`, `snd_hda_load_patch`, `snd_hda_sysfs_init`, `snd_hda_sysfs_clear`.

Dependencies:
- ALSA HDA core types like `struct hda_codec`, `snd_array_*`, `snd_hda_codec_reset`, `device_reprobe`, `snd_card_register`.
- Heavy use of `codec->user_mutex` to serialize sysfs-backed mutable arrays.
- Patch loader support is gated by `CONFIG_SND_HDA_PATCH_LOADER`.

Integration role:
- Bridges user/kernel tuning for codec pin configs, init verbs, and hints.
- Patch parser maps `[codec]`, `[verb]`, `[pincfg]`, `[hint]`, etc. to the same internal mutators used by sysfs stores.
- `snd_hda_dev_attr_groups` is the attribute group published by codec devices.

Risks:
- `get_line_from_fw()` calls `remove_trail_spaces(buf)` after advancing `buf` to the string terminator, so trailing-space stripping appears ineffective on the actual line buffer.
- Store handlers directly overwrite codec fields without validation beyond parse success; reconfiguration correctness depends on later reprobe/reset.
- `parse_hints()` caps entries at `MAX_HINTS`, but replacement frees only `hint->key`; `hint->val` relies on shared allocation layout.

Study notes:
- The `struct hda_hint` design intentionally stores `val` inside the same allocation as `key`.
- `guard(mutex)`/`scoped_guard` patterns are used throughout for lock lifetime safety.
