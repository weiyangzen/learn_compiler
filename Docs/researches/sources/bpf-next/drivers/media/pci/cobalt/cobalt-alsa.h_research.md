# Research: sources/bpf-next/drivers/media/pci/cobalt/cobalt-alsa.h

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-alsa.h`
- Purpose: ALSA-side state container for a Cobalt stream.
- Important symbols: `struct snd_cobalt_card` tracks stream/card pointers, capture ring position, playback ring position, active substreams, and playback-enabled flag.
- Dependencies: depends on `struct cobalt_stream` and ALSA substream types.
- Integration role: shared state between `cobalt-alsa-main.c`, `cobalt-alsa-pcm.c`, and the main Cobalt stream object.
- Risks: fields are manipulated from ALSA callbacks and VB2 worker threads with limited visible synchronization.
- Study notes: `alsa_record_cnt`/`alsa_playback_cnt` gate shared VB2 thread lifetime.
