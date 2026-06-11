# Research: sources/bpf-next/drivers/media/pci/cx88/cx88-blackbird.c

Source group: `group-002162-0f0fb74e9c77`
Grouped report: `Docs/researches/groups/group-002162-0f0fb74e9c77_research.md`

## `sources/bpf-next/drivers/media/pci/cx88/cx88-blackbird.c`
- Purpose: V4L2 MPEG-capture driver for cx23416-based “blackbird” encoder boards connected through the cx2388x host port.
- Important symbols: host-port helpers `host_setup`, `memory_read/write`, `register_read/write`; firmware mailbox path `blackbird_mbox_func`, `blackbird_api_cmd`, `blackbird_find_mailbox`, `blackbird_load_firmware`; codec lifecycle `blackbird_initialize_codec`, `blackbird_start_codec`, `blackbird_stop_codec`; vb2 ops and V4L2 ioctls; `cx8802_blackbird_driver`.
- Dependencies: shared MPEG-side device `struct cx8802_dev`, firmware loader (`CX2341X_FIRM_ENC_FILENAME`), cx2341x control handler APIs, vb2 DMA-SG capture buffers, tuner/video helpers from the shared core, and host-port GPIO/MMIO registers.
- Integration role: plugs into the shared `cx8802` function-2 framework as `CX88_MPEG_BLACKBIRD`, exposes a `video_device` producing `V4L2_PIX_FMT_MPEG`, and arbitrates hardware access on boards that can also run DVB or analog functions.
- Risks: many firmware/API call return codes are ignored after initialization; `blackbird_register_video()`’s failure is not checked in probe; mailbox search linearly scans the uploaded firmware image; behavior depends on board-specific GPIO bus muxing, especially HVR1300 acquire/release hooks.
- Study notes: the essential mental model is “cx88 host interface + uploaded cx23416 firmware + mailbox command API”. The vb2 layer is comparatively standard; the firmware protocol is the unusual part.
