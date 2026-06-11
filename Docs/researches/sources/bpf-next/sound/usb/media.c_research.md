# Research: sources/bpf-next/sound/usb/media.c

Source group: `group-004405-64fbae875ad1`
Grouped report: `Docs/researches/groups/group-004405-64fbae875ad1_research.md`

## `sources/bpf-next/sound/usb/media.c`
- **Purpose:** Adds Media Controller entity/link management around the USB-audio ALSA driver so PCM streams and mixers can participate in a shared media graph.
- **Important symbols:** `snd_media_stream_init()` creates a per-stream `media_ctl`, entity, interface devnode, and mixer-to-stream link; `snd_media_start_pipeline()` / `snd_media_stop_pipeline()` call the media device’s `enable_source`/`disable_source`; `snd_media_mixer_init()` creates `MEDIA_ENT_F_AUDIO_MIXER` entities for mixer interfaces.
- **Dependencies:** Media Controller core (`media_device_*`, `media_entity_*`, `media_create_*`), ALSA USB structs (`snd_usb_audio`, `snd_usb_substream`), and mixer/card definitions from local headers.
- **Integration role:** This is optional glue used by USB-audio card setup/teardown. It creates one media device per USB audio device, then adds mixer/control/PCM nodes into that graph.
- **Risks:** `media_entity_pads_init()` return values are not checked in stream or mixer setup. Stream init links to every entity whose function is `MEDIA_ENT_F_AUDIO_MIXER`, so multi-mixer devices may accumulate multiple enabled links. Cleanup removes devnodes/entities, but link lifetime relies on media-core cleanup semantics rather than explicit link teardown everywhere.
- **Study notes:** Playback streams use mixer pad `1`; capture streams use pad `2`. The control interface devnode is shared across mixers via `chip->ctl_intf_media_devnode`.
