# Research: sources/bpf-next/drivers/media/usb/as102/as102_drv.h

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/as102/as102_drv.h`
- Purpose: shared driver-private declarations for AS102 core and USB transport.
- Important symbols: `struct as10x_bus_adapter_t` wraps USB device, transport token storage, command buffers, sequence ID, and bus-private ops; `struct as102_dev_t` adds DVB adapter/frontend/demux state plus USB stream resources.
- Dependencies/integration: includes command, handle, and USB-driver headers; this is the structural contract shared across `as102_drv.c`, firmware code, command helpers, and USB glue.
- Risks/study notes: `stream` plus `stream_urb[MAX_STREAM_URB]` are owned by the USB layer, while DVB fields are owned by the driver layer; that split is important when tracing lifetime issues.
