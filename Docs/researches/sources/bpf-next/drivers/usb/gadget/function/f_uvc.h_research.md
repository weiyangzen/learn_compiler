# Research: sources/bpf-next/drivers/usb/gadget/function/f_uvc.h

Source group: `group-003418-221a57338000`
Grouped report: `Docs/researches/groups/group-003418-221a57338000_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_uvc.h`
- Purpose: minimal public header for the UVC gadget function’s externally-invoked control and connection hooks.
- Important symbols/configuration: forward declaration `struct uvc_device`; exported functions `uvc_function_setup_continue()`, `uvc_function_connect()`, and `uvc_function_disconnect()`.
- Dependencies: consumers must already know `struct uvc_device` from the UVC gadget implementation.
- Integration role: lets other UVC components resume ep0 after userspace handling and activate/deactivate the function without exposing full internals.
- Risks: API surface is tiny and opaque, so callers depend on hidden state/lifetime rules from `f_uvc.c`.
- Study notes: this is purely an integration header, not a descriptor or data-layout definition.
