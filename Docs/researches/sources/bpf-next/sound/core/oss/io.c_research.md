# Research: sources/bpf-next/sound/core/oss/io.c

Source group: `group-004207-0fe6e008c964`
Grouped report: `Docs/researches/groups/group-004207-0fe6e008c964_research.md`

## `sources/bpf-next/sound/core/oss/io.c`
- Purpose: OSS PCM plugin endpoint that bridges plugin channel buffers to actual `snd_pcm_oss_*` read/write operations.
- Important symbols: transfer callbacks `io_playback_transfer()` / `io_capture_transfer()`, `io_src_channels()`, builder `snd_pcm_plugin_build_io()`.
- Integration: wraps interleaved I/O via `snd_pcm_oss_write3/read3` and noninterleaved I/O via vector forms `writev3/readv3`; derives runtime format from `snd_pcm_hw_params`.
- Key behavior: for noninterleaved mode, `plugin->extra_data` stores a per-channel pointer array passed to the OSS readv/writev helpers.
- Risks: builder assumes the plugin framework allocated `sizeof(void *) * channels` extra space; bad access mode or invalid `plug/params` immediately returns `-ENXIO`.
- Study notes: playback interleaved mode installs `client_channels = io_src_channels()` so client buffers are marked wanted at the plugin boundary.
