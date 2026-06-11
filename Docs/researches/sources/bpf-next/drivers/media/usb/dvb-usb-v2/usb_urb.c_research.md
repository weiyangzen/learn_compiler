# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/usb_urb.c

Source group: `group-002248-060a57e63bdd`
Grouped report: `Docs/researches/groups/group-002248-060a57e63bdd_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/usb_urb.c`
- Purpose: generic DVB USB library code for allocating, submitting, reconfiguring, completing, and freeing bulk/isoc URBs for streaming.
- Important symbols: `usb_urb_initv2()`, `usb_urb_submitv2()`, `usb_urb_killv2()`, `usb_urb_reconfig()`, `usb_urb_exitv2()`, and the shared completion handler `usb_urb_complete()`.
- Dependencies: works on `struct usb_data_stream` and `struct usb_data_stream_properties` from the DVB USB core.
- Integration role: reusable transport backend used by device drivers that provide endpoint/packet geometry and a `stream->complete` callback.
- Risks: completion handler resubmits URBs after most statuses, so repeated transient failures can loop; reconfiguration only works if existing buffers are already large enough; all transport-type branching is runtime rather than type-safe.
- Study notes: isoc completion dispatches each frame descriptor individually, while bulk completion forwards the full transfer buffer as one chunk.
