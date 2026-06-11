# Research: sources/bpf-next/sound/core/oss/pcm_plugin.h

Source group: `group-004208-9e7f33201e0f`
Grouped report: `Docs/researches/groups/group-004208-9e7f33201e0f_research.md`

## `sources/bpf-next/sound/core/oss/pcm_plugin.h`
- Purpose: public interface for the OSS PCM plugin subsystem, defining plugin/channel/format structures, builder APIs, transfer helpers, and debug macro wiring.
- Important symbols/configuration: `struct snd_pcm_plugin`, `struct snd_pcm_plugin_channel`, `struct snd_pcm_plugin_format`; action enum `INIT`/`PREPARE`; builder entry points like `snd_pcm_plugin_build_rate()` and `snd_pcm_plugin_build_route()`; fallback inline stubs when `CONFIG_SND_PCM_OSS_PLUGINS` is disabled.
- Dependencies: ALSA PCM types such as `snd_pcm_format_t`, `snd_pcm_access_t`, `struct snd_pcm_substream`, and `struct snd_pcm_hw_params`.
- Integration role: shared contract between the OSS emulation layer and concrete plugin implementations (`rate.c`, `route.c`, and unavailable plugin files). It also exposes `snd_pcm_oss_write3/read3/writev3/readv3()` used by plugin I/O code.
- Risks: interface is tightly coupled to runtime-owned plugin lists and to frame/area semantics; misuse of `access`, `src_frames`, `dst_frames`, or channel counts can corrupt data flow. The header’s disabled-plugin inline `snd_pcm_plug_slave_format()` returns `int`, unlike the enabled declaration returning `snd_pcm_format_t`, which is compatible in practice but worth noticing.
- Study notes: understand this header before reading plugin implementations; it defines the abstraction boundary and the exact responsibilities of per-plugin `transfer`, frame-mapping, and optional `action` callbacks.
