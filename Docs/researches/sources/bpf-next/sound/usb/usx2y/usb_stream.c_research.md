# Research: sources/bpf-next/sound/usb/usx2y/usb_stream.c

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/usb/usx2y/usb_stream.c`
- Purpose: generic isochronous USB stream engine that pairs capture/playback URBs, shapes packet sizes, and manages stream startup/synchronization.
- Important symbols/configuration: `usb_stream_new()/free()/start()/stop()`, `playback_prep_freqn()`, `usb_stream_prepare_playback()`, `stream_start()`, `stream_idle()`, and Q16.16 rate helpers for full/high speed.
- Dependencies/integration: depends on the UAPI `struct usb_stream` layout and packet metadata from [`usb_stream.h`](sources/bpf-next/sound/usb/usx2y/usb_stream.h) / `<uapi/sound/usb_stream.h>`; allocates URBs and shared read/write pages directly.
- Risks/study notes: much of the logic is manual offset arithmetic over shared pages and URB packet descriptors, so invariants like `idle_outsize`, `sync_packet`, and `iso_frame_balance` are the main study points; validation is defensive but shallow, often degrading to `usb_stream_xrun`.
