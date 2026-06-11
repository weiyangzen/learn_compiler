# Research: sources/bpf-next/drivers/media/pci/cobalt/cobalt-alsa-pcm.c

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-alsa-pcm.c`
- Purpose: PCM capture/playback implementation for HDMI audio carried through Cobalt VB2 queues.
- Important symbols: hardware caps in `snd_cobalt_hdmi_capture`/`snd_cobalt_playback`; `sample_cpy()` and `pb_sample_cpy()` remap/repack 8-channel HDMI sample ordering; `alsa_fnc()`/`alsa_pb_fnc()` are VB2 thread callbacks; capture/playback `open/close/prepare/trigger/pointer` ops manage `vb2_thread_start/stop`.
- Dependencies: ALSA PCM core, VB2 queue threading, `struct cobalt_stream` queues populated by the video driver.
- Integration role: consumes/produces payloads from the same DMA-backed queue infrastructure as video, exposing them as ALSA PCM streams.
- Risks: sample packing assumes fixed 8*4-byte HDMI framing and hardcoded channel map; no explicit locking around several state fields except pointer updates; playback uses `pb_count`/`pb_pos` modulo logic that is easy to misread and could underrun silently.
- Study notes: capture copies from hardware packet layout into ALSA interleaved frames; playback inverts that transformation back into the transport format.
