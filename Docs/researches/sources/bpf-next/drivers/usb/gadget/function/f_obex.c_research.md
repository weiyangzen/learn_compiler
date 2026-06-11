# Research: sources/bpf-next/drivers/usb/gadget/function/f_obex.c

Source group: `group-003417-e2c63fcad193`
Grouped report: `Docs/researches/groups/group-003417-e2c63fcad193_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_obex.c`
- Purpose: implements a USB CDC OBEX gadget function as a thin `gserial` byte-stream passthrough; protocol handling is intentionally left to user space.
- Core state is `struct f_obex`, which embeds `struct gserial` plus control/data interface IDs, current altsetting, and allocated serial line number.
- Descriptor model is CDC OBEX-specific: one control interface, one data interface with alt `0` NOP and alt `1` active bulk IN/OUT, plus CDC header/union/OBEX functional descriptors. Only FS/HS descriptors are provided.
- `obex_set_alt()` is the operational switch: control interface only accepts alt `0`; data interface accepts `0/1`, disconnects existing `gserial`, configures endpoints by speed, and connects on alt `1`. `obex_disable()` always disconnects.
- `obex_connect()` / `obex_disconnect()` call `usb_function_activate()` / `usb_function_deactivate()`, and `bind_deactivated = true` means enumeration can be held off until the backing serial service is ready.
- Integration points: depends on `u_serial.h` (`gserial_*`, line allocation, connect/disconnect), configfs uses `struct f_serial_opts`, and `DECLARE_USB_FUNCTION_INIT(obex, ...)` registers the function for gadget composition.
- Risks/study notes: global static descriptors are patched at bind time, so correctness relies on serialized bind/setup paths; `cur_alt` is shared across both interfaces; `can_support_obex()` hard-requires altsetting support; no SuperSpeed support is present.
