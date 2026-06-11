# Research: sources/bpf-next/sound/core/oss/rate.c

Source group: `group-004208-9e7f33201e0f`
Grouped report: `Docs/researches/groups/group-004208-9e7f33201e0f_research.md`

## `sources/bpf-next/sound/core/oss/rate.c`
- Purpose: simple OSS PCM rate-conversion plugin implementing linear interpolation for `S16` audio when source and destination rates differ.
- Important symbols/configuration: fixed-point constants `SHIFT`, `BITS`, `R_MASK`; per-channel history in `struct rate_channel`; plugin-private state in `struct rate_priv` (`pitch`, `pos`, old frame caches, function pointer); transfer kernels `resample_expand()` and `resample_shrink()`.
- Dependencies: plugin framework from `pcm_plugin.h`, ALSA PCM format assumptions, and `snd_pcm_area_silence()` for disabled channels.
- Integration role: instantiated by `snd_pcm_plug_format_plugins()` when sample rates differ. It only accepts equal channel counts and `SNDRV_PCM_FORMAT_S16` on both sides, so upstream logic converts format first if needed.
- Risks: intentionally simple resampler quality; only supports `S16`; stateful interpolation across calls means reset/init paths matter; frame conversion caches (`old_src_frames`, `old_dst_frames`) are optimization-sensitive and could hide sizing bugs if assumptions change.
- Study notes: `snd_pcm_plugin_build_rate()` is the construction entry point; `rate_src_frames()` and `rate_dst_frames()` define how buffer requirements propagate through the chain; transfer code operates directly on `signed short` samples with per-channel stepping.
