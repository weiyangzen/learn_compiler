# Research: sources/bpf-next/sound/virtio/virtio_chmap.c

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/virtio/virtio_chmap.c`
- Purpose: parses VirtIO channel-map descriptors and exposes ALSA channel-map controls per PCM stream.
- Important symbols/configuration: `g_v2a_position_map[]`, `virtsnd_chmap_parse_cfg()`, `virtsnd_chmap_build_devs()`, and helper `virtsnd_chmap_add_ctls()`.
- Dependencies/integration: uses control-query infrastructure to fetch `virtio_snd_chmap_info`, groups maps by PCM `nid`/direction via `virtsnd_pcm_find_or_create()` and `virtsnd_pcm_find()`, then calls ALSA `snd_pcm_add_chmap_ctls()`.
- Risks/study notes: invalid device-reported channel positions fail initialization hard with `-EINVAL`; the code first counts maps per stream, then reallocates per-stream arrays and repopulates them in a second pass.
