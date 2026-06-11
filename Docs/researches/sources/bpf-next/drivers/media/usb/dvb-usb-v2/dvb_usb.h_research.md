# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/dvb_usb.h

Source group: `group-002247-51405d1538a4`
Grouped report: `Docs/researches/groups/group-002247-51405d1538a4_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/dvb_usb.h`
- Purpose: core public header for the dvb-usb-v2 framework: object model, helper macros, stream descriptor macros, driver/device property structs, and exported function prototypes.
- Important symbols/config: `struct dvb_usb_device_properties` is the central callback table; `struct dvb_usb_adapter_properties`, `struct dvb_usb_device`, `struct dvb_usb_adapter`, and `struct usb_data_stream` define the runtime model; `DVB_USB_DEVICE`, `DVB_USB_STREAM_BULK`, and `DVB_USB_STREAM_ISOC` are the main driver-side construction macros.
- Dependencies/integration: pulls Linux USB/input/firmware and DVB/media core headers; every leaf driver in this subset depends on its types and lifecycle contracts.
- Risks: many behaviors are callback-driven and optional, so leaf drivers must respect subtle expectations around `power_ctrl`, `frontend_ctrl`, `streaming_ctrl`, RC, and adapter counts; object relationships are macro-based and easy to misuse if IDs are inconsistent.
- Study notes: understanding this file first makes the device-specific files much easier to read, especially the distinction between device-level callbacks and per-adapter streaming/frontend behavior.
