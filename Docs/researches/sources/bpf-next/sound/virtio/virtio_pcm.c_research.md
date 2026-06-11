# Research: sources/bpf-next/sound/virtio/virtio_pcm.c

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/sound/virtio/virtio_pcm.c`
- Purpose: core virtio-snd PCM discovery/build path. It translates device-reported stream capabilities into ALSA `snd_pcm_hardware`, groups substreams by node ID, creates ALSA PCM devices, and handles a small part of runtime event processing.
- Important symbols/configuration: module params `pcm_buffer_ms`, `pcm_periods_min/max`, `pcm_period_ms_min/max`; format/rate maps `g_v2a_format_map` and `g_v2a_rate_map`; `virtsnd_pcm_build_hw()`, `virtsnd_pcm_parse_cfg()`, `virtsnd_pcm_build_devs()`, `virtsnd_pcm_validate()`.
- Dependencies: ALSA PCM core, virtio config reads (`virtio_cread_le`), virtio-snd control query path (`virtsnd_ctl_query_info`), list management, workqueues, and declarations from `virtio_card.h`/`virtio_pcm.h`.
- Integration role: `parse_cfg()` allocates `snd->substreams`, pre-inits locks/work/waitqueue, fetches `virtio_snd_pcm_info`, assigns `nid`/direction, and counts streams per logical PCM; `build_devs()` later allocates ALSA PCM objects and binds ALSA substreams back to `virtio_pcm_substream`.
- Risks: `buffer_bytes_max`/period math uses integer division by `MSEC_PER_SEC`, so sub-1000 Hz fractions are truncated; format loop assumes every set virtio format maps cleanly to an ALSA format; `VIRTIO_SND_EVT_PCM_PERIOD_ELAPSED` is still TODO for shared-memory transport.
- Study notes: the split between capability parsing here, message transport in `virtio_pcm_msg.c`, and ALSA callbacks in `virtio_pcm_ops.c` is the main architectural seam.
