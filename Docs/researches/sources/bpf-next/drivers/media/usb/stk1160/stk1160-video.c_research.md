# Research: sources/bpf-next/drivers/media/usb/stk1160/stk1160-video.c

Source group: `group-002268-cdcea3e6eaa5`
Grouped report: `Docs/researches/groups/group-002268-cdcea3e6eaa5_research.md`

## `sources/bpf-next/drivers/media/usb/stk1160/stk1160-video.c`
- Purpose: isochronous USB transport, packet parsing, field/frame assembly, and URB lifecycle for STK1160 video streaming.
- Important symbols: module param `debug`; buffer helpers `stk1160_next_buffer()` / `stk1160_buffer_done()`; packet copier `stk1160_copy_video()`; parser `stk1160_process_isoc()`; URB management `stk1160_alloc_isoc()`, `stk1160_cancel_isoc()`, `stk1160_free_isoc()`, `stk1160_uninit_isoc()`.
- Integration role: this is the data path behind `stk1160_start_streaming()` and `stk1160_stop_streaming()` from `stk1160-v4l.c`; it converts isochronous packets into interlaced UYVY frames queued through vb2.
- Dependencies: USB isochronous APIs, vb2 buffer objects, and state in `struct stk1160`.
- Risks: framing relies on packet marker bytes `0xc0` / `0x80`; if the incoming standard is misdetected or stream markers drift, the copy logic logs many bounds warnings and can drop/garble frames. URB allocation intentionally tolerates fewer buffers than requested, which helps low-memory systems but complicates throughput expectations.
- Study notes: field interlacing is reconstructed manually by alternating line destinations; `buf->odd` and `buf->pos` are the key state. `URB_NO_TRANSFER_DMA_MAP` plus `usb_alloc_noncoherent()` makes the transport path DMA-sensitive.
