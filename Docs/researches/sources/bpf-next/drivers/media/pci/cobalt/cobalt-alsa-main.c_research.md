# Research: sources/bpf-next/drivers/media/pci/cobalt/cobalt-alsa-main.c

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-alsa-main.c`
- Purpose: ALSA card wrapper for one Cobalt audio stream.
- Important symbols: `cobalt_alsa_init()` allocates `snd_card`, binds `struct snd_cobalt_card`, sets names, creates PCM via `snd_cobalt_pcm_create()`, and registers the card; `cobalt_alsa_exit()` frees it.
- Dependencies: ALSA core plus `struct cobalt_stream` from the main driver.
- Integration role: bridges a per-stream video/audio pipeline into an ALSA device, storing backpointer in `s->alsa`.
- Risks: error path does both `snd_card_free(sc)` and `kfree(cobsc)` although private free also frees `cobsc`, so lifetime needs scrutiny; comments reference ALSA driver-writing steps but no locking is present around `s->alsa`.
- Study notes: naming uses `cobalt->instance` and `video_channel`, so each stream gets a distinct ALSA identity.
