# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-fileops.c

Source group: `group-002167-7a4fb4654f19`
Grouped report: `Docs/researches/groups/group-002167-7a4fb4654f19_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-fileops.c`
Purpose: userspace stream/file lifecycle: open/close, read/write, poll, stream claiming, capture/decoding start/stop, VBI side-stream handling, radio switching, and buffer movement.

Important symbols/configuration:
- `ivtv_claim_stream` / `ivtv_release_stream`: ownership model for streams, including automatic VBI companion claims and reinsertion IRQ enable/disable.
- `ivtv_get_buffer`, `ivtv_read`, `ivtv_copy_buf_to_user`: read path with queue handling, MPEG byte swapping, VBI processing, embedded sliced-VBI extraction, EOS handling, and blocking/nonblocking behavior.
- `ivtv_write`: decode-path write handling, including YUV frame-size synchronization, queue filling, DMA scheduling, and VBI output writes for `VOUT`.
- `ivtv_start_capture`, `ivtv_stop_capture`, `ivtv_start_decoding`, `ivtv_stop_decoding`: high-level stream state transitions.
- `ivtv_v4l2_enc_poll` / `ivtv_v4l2_dec_poll`: readiness and event exposure.
- `ivtv_open` / `ivtv_v4l2_close`: firmware health checks, radio mode switching, mutual exclusion between MPG and YUV decode devices, and `ivtv_open_id` allocation.
- `ivtv_mute` / `ivtv_unmute`: encoder audio mute sequencing.

Dependencies/integration:
- Sits on top of queue, IRQ, VBI, YUV, routing, firmware, mailbox, and stream-control helpers.
- This is the primary bridge from V4L2 file operations to internal stream/DMA machinery.

Risks:
- Stream ownership rules are subtle, especially for internally used VBI streams and mixed app/internal consumption.
- MPEG read path scans byte streams for PES/pack markers to splice inserted VBI payloads; format assumptions are fragile.
- Blocking paths temporarily drop `serialize_lock` while waiting, so ordering with IRQ/DMA completion must stay correct.
- Radio open/close reprograms tuner/audio/crystal settings and assumes no concurrent capture on singular-file access.

Study notes:
- The queue model has distinct `q_free`, `q_full`, `q_io`, `q_dma`, `q_predma`.
- Capture and decode paths are structurally different: read-side pulls completed buffers, write-side stages data until firmware requests DMA.
