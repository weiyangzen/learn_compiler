# Research: sources/bpf-next/drivers/media/usb/usbtv/usbtv.h

Source group: `group-002269-bf8817ea13d2`
Grouped report: `Docs/researches/groups/group-002269-bf8817ea13d2_research.md`

## `sources/bpf-next/drivers/media/usb/usbtv/usbtv.h`
- Purpose: shared definitions for the `usbtv` driver: hardware constants, chunk parsing macros, per-device state, and cross-file prototypes.
- Important symbols/configuration: endpoint IDs (`0x81` video, `0x83` audio), register base/request IDs, isoch/bulk sizing constants, chunk-header macros (`USBTV_MAGIC_OK`, `USBTV_FRAME_ID`, `USBTV_ODD`, `USBTV_CHUNK_NO`), `USBTV_TV_STD`, and `struct usbtv`.
- Dependencies: USB, V4L2, videobuf2, ALSA types.
- Integration role: central ABI between `usbtv-core.c`, `usbtv-video.c`, and `usbtv-audio.c`; `struct usbtv` holds both V4L2 and ALSA state plus USB-transfer bookkeeping.
- Risks: the `USBTV_ODD` macro shifts by `15` after masking `0x0000f000`, which is unusual and worth double-checking when reasoning about field detection; many constants are magic numbers derived from reverse engineering.
- Study notes: `struct usbtv` layout makes lifetime coupling explicit: one USB device object owns both video and audio subsystems.
