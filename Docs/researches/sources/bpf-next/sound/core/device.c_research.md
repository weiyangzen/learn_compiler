# Research: sources/bpf-next/sound/core/device.c

Source group: `group-004207-0fe6e008c964`
Grouped report: `Docs/researches/groups/group-004207-0fe6e008c964_research.md`

## `sources/bpf-next/sound/core/device.c`
- Purpose: generic per-card device lifecycle manager for ALSA subdevices/components.
- Important symbols: `snd_device_new()`, `snd_device_register()`, `snd_device_disconnect()`, `snd_device_free()`, plus `*_all()` bulk helpers.
- Key behavior: devices are stored in `card->devices` sorted by `enum snd_device_type`; registration runs forward, disconnect/free run reverse to preserve teardown order.
- Integration: each device is keyed by its `device_data` pointer and uses callback table `struct snd_device_ops` (`dev_register`, `dev_disconnect`, `dev_free`).
- Risks: `device_data` identity must be unique and stable; freeing/removing unknown devices only logs debug output, so callers must track lifecycle carefully.
- Study notes: `snd_device_free_all()` intentionally skips `SNDRV_DEV_CONTROL` and `SNDRV_DEV_LOWLEVEL` on the first reverse pass, then frees remaining entries on a second pass.
