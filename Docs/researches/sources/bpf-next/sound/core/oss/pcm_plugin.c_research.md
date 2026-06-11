# Research: sources/bpf-next/sound/core/oss/pcm_plugin.c

Source group: `group-004208-9e7f33201e0f`
Grouped report: `Docs/researches/groups/group-004208-9e7f33201e0f_research.md`

## `sources/bpf-next/sound/core/oss/pcm_plugin.c`
- Purpose: shared kernel-side PCM plugin framework used by OSS emulation for format/rate/channel/access adaptation between client-visible OSS settings and hardware-supported ALSA settings.
- Important symbols/configuration: `snd_pcm_plugin` lifecycle (`snd_pcm_plugin_build`, `snd_pcm_plugin_free`, `snd_pcm_plug_alloc`); frame-size propagation helpers `calc_dst_frames()` / `calc_src_frames()` and public wrappers `snd_pcm_plug_client_size()` / `snd_pcm_plug_slave_size()`; plugin-chain builder `snd_pcm_plug_format_plugins()`; transfer engines `snd_pcm_plug_write_transfer()` and `snd_pcm_plug_read_transfer()`.
- Dependencies: `pcm_plugin.h` structures and builder prototypes, ALSA format/mask APIs, and plugin-specific builders implemented elsewhere (`*_linear`, `*_mulaw`, `*_rate`, `*_route`, `*_copy`, `*_io`).
- Integration role: `pcm_oss.c` uses this file to decide whether direct hardware access is possible and, if not, construct an ordered transformation chain. It also provides generic channel-buffer setup and area-copy/silence primitives used by specific plugins.
- Risks: buffer sizing and frame conversion are central correctness points; plugin chains differ for playback vs capture; format fallback logic broadens “linear-compatible” masks and then chooses a “best” format heuristically, so behavior depends on mask contents and ordering in `preferred_formats[]`.
- Study notes: `snd_pcm_plug_format_plugins()` encodes the policy order: optional mulaw linearization, channel reduction, resampling, format conversion, channel expansion, then interleave copy. `snd_pcm_area_copy()` / `snd_pcm_area_silence()` are low-level helpers worth tracing because many plugins rely on them.
