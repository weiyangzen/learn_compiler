# Research: sources/bpf-next/sound/usb/usx2y/us144mkii_capture.c

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/usb/usx2y/us144mkii_capture.c`
- Purpose: ALSA capture-side PCM ops plus deferred decode/copy path for proprietary raw USB capture blocks.
- Important symbols/configuration: `tascam_capture_ops`, `decode_tascam_capture_block()`, `tascam_capture_work_handler()`, and `capture_urb_complete()`; the decode path transforms 512-byte raw blocks into 8 frames of 4-channel audio and then routes them.
- Dependencies/integration: uses `tascam_pcm_hw`, shared PCM trigger/hw_params helpers, capture routing from [`us144mkii_pcm.c`](sources/bpf-next/sound/usb/usx2y/us144mkii_pcm.c), and ring/decode buffers allocated in `tascam_alloc_urbs()`.
- Risks/study notes: capture ring-buffer overflow is not explicitly detected, so producer overrun can silently overwrite unread data; the final ALSA copy extracts bytes `1..3` from 32-bit decoded samples, which assumes little-endian layout and the earlier `<< 8` alignment; period notification is not driven here but by feedback URBs in playback code.
