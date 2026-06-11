# Research: sources/bpf-next/drivers/media/usb/dvb-usb/usb-urb.c

Source group: `group-002252-d77760225504`
Grouped report: `Docs/researches/groups/group-002252-d77760225504_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/usb-urb.c`
- Purpose: generic URB allocation, submission, completion, and teardown logic for `dvb-usb` streaming, covering both bulk and isochronous modes.
- Important symbols: `usb_urb_complete()`, `usb_urb_submit()`, `usb_urb_kill()`, `usb_urb_init()`, `usb_urb_exit()`, plus internal buffer allocators for coherent DMA storage.
- Integration role: this is the transport backend consumed by drivers through the `usb_data_stream` and `usb_data_stream_properties` structs declared in `dvb-usb.h`; drivers supply only the `complete` callback and stream parameters.
- Behavior: completion handler dispatches payload slices per isoc frame or whole bulk transfers, then resubmits the URB automatically.
- Dependencies: `dvb-usb-common.h` for logging helpers and core framework context; Linux USB coherent DMA APIs.
- Risks: completion unconditionally resubmits URBs after most statuses, so caller teardown relies on `usb_kill_urb()` racing correctly. Errors from the resubmission in `usb_urb_complete()` are ignored.
