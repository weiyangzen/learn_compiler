# Research: sources/bpf-next/drivers/mfd/wm97xx-core.c

Source group: `group-002299-bba1fd6a6af9`
Grouped report: `Docs/researches/groups/group-002299-bba1fd6a6af9_research.md`

## `sources/bpf-next/drivers/mfd/wm97xx-core.c`
- Purpose: AC97-based MFD core for WM9705/WM9712/WM9713 codecs. It identifies the codec by AC97 vendor ID, creates an AC97 regmap with variant-specific defaults, and registers child devices for codec and touchscreen support.
- Important symbols: vendor ID constants `WM9705_VENDOR_ID`, `WM9712_VENDOR_ID`, `WM9713_VENDOR_ID`; per-variant `regmap_config`s and default tables; `wm97xx_readable_reg()`/`wm97xx_writeable_reg()` plus `wm9712_volatile_reg()`; `wm97xx_ac97_probe()/wm97xx_ac97_remove()`; MFD cell arrays `wm9705_cells`, `wm9712_cells`, `wm9713_cells`.
- Dependencies/configuration: depends on the AC97 codec framework, `snd_ac97_compat_alloc()/release()`, `devm_regmap_init_ac97()`, and MFD core registration. Platform data is sourced from `snd_ac97_codec_get_platdata()` and passed down to children as `struct wm97xx_platform_data`.
- Integration role: bridges the legacy AC97 transport into Linux MFD children. It is the only place in this subset that turns an `ac97_codec_device` into codec/touchscreen subdevices with a shared regmap and AC97 handle.
- Risks: the static `wm97xx_cells[]` arrays are mutated in probe to inject `platform_data` and `pdata_size`; that shared mutable state is risky if multiple devices probe concurrently. `struct wm97xx_priv` contains an unused `regmap` field in this visible code. Module description omits WM9705 even though it is supported.
- Study notes: the probe flow is “allocate private state -> allocate compat AC97 wrapper -> choose variant by vendor ID -> stamp shared child platform data -> create AC97 regmap -> add MFD children”. WM9712 gets a custom volatile override for `AC97_REC_GAIN`; the other variants reuse default AC97 volatility rules.
