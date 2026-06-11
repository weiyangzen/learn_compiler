# Research: sources/bpf-next/include/xen/interface/io/usbif.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/io/usbif.h`
Purpose: pvUSB frontend/backend ABI with separate URB and connection rings plus detailed request encoding. Important symbols are pipe bitfield masks/helpers (`XENUSB_PIPE_*`, `xenusb_pipe*()`), `XENUSB_MAX_SEGMENTS_PER_REQUEST`, `XENUSB_RING_SIZE`, `struct xenusb_request_segment`, `struct xenusb_urb_{request,response}`, `struct xenusb_conn_{request,response}`, status/speed codes, and `DEFINE_RING_TYPES` for `xenusb_urb` and `xenusb_conn`; dependencies are `ring.h` and `grant_table.h`. Risks/study notes: the `pipe` field is manually packed and must be decoded exactly, USB hotplug and URB I/O use different shared rings, unlink/cancel is encoded as a special request mode, and the interface currently documents USB 1.1/2.0 with USB 3.0 noted as unsupported.
