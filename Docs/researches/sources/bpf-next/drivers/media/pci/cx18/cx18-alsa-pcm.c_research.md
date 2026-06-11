# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-alsa-pcm.c

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-alsa-pcm.c`
- Purpose: ALSA PCM capture implementation consuming cx18 PCM encoder data.
- Important symbols: `snd_cx18_hw_capture` defines fixed 48 kHz stereo S16_LE caps; `cx18_alsa_announce_pcm_data()` copies encoder-produced PCM into ALSA ring buffer and advances period state; capture open/close claim/release the cx18 PCM stream and install/remove `cx->pcm_announce_callback`.
- Dependencies: cx18 stream/fileops/queue logic, ALSA PCM core.
- Integration role: callback endpoint for firmware/mailbox-delivered audio data from the main cx18 driver.
- Risks: `snd_cx18_pcm_trigger()` ignores `cmd` and always returns 0; open path sets `CX18_F_S_STREAMING` twice and relies on cx18 stream flags for mutual exclusion; capture buffer copy path uses only `snd_pcm_stream_lock`, while pointer read uses separate spinlock.
- Study notes: unlike Cobalt, data arrives from cx18 encoder callbacks, not VB2 queue threads.
