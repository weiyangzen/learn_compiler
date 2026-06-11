# Research: sources/bpf-next/sound/usb/usx2y/usb_stream.h

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/usb/usx2y/usb_stream.h`
- Purpose: kernel-side interface for the generic USB stream engine.
- Important symbols/configuration: `struct usb_stream_kernel`, `USB_STREAM_NURBS`, `USB_STREAM_URBDEPTH`, and the `usb_stream_*` API.
- Dependencies/integration: wraps UAPI `struct usb_stream`, stores URB pointers/state, and is included by engine users that need synchronous in/out isoch transport.
- Risks/study notes: the struct mixes shared-memory state (`s`, `write_page`) with runtime scheduling state (`out_phase`, `freqn`, `iso_frame_balance`), so ownership/lifetime pairing with `usb_stream_free()` is central.
