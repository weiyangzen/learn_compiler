# Research: sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/bcm2835-vchiq.c

Source group: `group-003351-88a151c3b4ec`
Grouped report: `Docs/researches/groups/group-003351-88a151c3b4ec_research.md`

## `sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/bcm2835-vchiq.c`
- Purpose: firmware transport layer between ALSA stream objects and the VideoCore audio service over VCHIQ.
- Important symbols/configuration: per-stream transport state `struct bcm2835_audio_instance`; module param `force_bulk`; message send helpers `bcm2835_audio_send_msg*`; callback `audio_vchi_callback`; service lifetime helpers `vc_vchi_audio_init/deinit`; public operations `bcm2835_audio_open/close/set_ctls/set_params/start/stop/drain/write`.
- Dependencies: Raspberry Pi VCHIQ APIs, completion/mutex primitives, `vc_vchi_audioserv_defs.h`, `bcm2835.h`.
- Integration role: this is the actual backend used by PCM/control code; it serializes firmware requests and handles completion notifications that drive ALSA period progress.
- Risks: `bcm2835_audio_write()` reuses `status` across a multi-message loop and only checks the final send result; if an earlier queued message failed but a later one succeeded, error reporting would be wrong; timeouts are hardcoded to 10 seconds; callback assumes only `RESULT` and `COMPLETE` matter; `bcm2835_audio_drain()` is explicitly marked as not working as expected.
- Study notes: peer-version negotiation decides between bulk transfer and chunked kernel messages (`max_packet` 0 vs 4000), which is central to throughput behavior.
