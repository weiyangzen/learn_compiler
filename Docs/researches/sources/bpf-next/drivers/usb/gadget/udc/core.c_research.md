# Research: sources/bpf-next/drivers/usb/gadget/udc/core.c

Source group: `group-003424-2f4d927ac952`
Grouped report: `Docs/researches/groups/group-003424-2f4d927ac952_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/core.c`
- Purpose: generic UDC framework used by all gadget-device controllers. It wraps endpoint ops, manages gadget/UDC registration and binding, handles connect/disconnect policy, DMA mapping helpers, sysfs exposure, and gadget-bus matching.
- Important symbols: internal `struct usb_udc`; wrapper APIs `usb_ep_enable/disable/queue/dequeue/set_halt/...`, `usb_gadget_*` helpers, DMA helpers `usb_gadget_map_request*`, registration helpers `usb_initialize_gadget`, `usb_add_gadget*`, `usb_del_gadget*`, binding path `gadget_bind_driver()/gadget_unbind_driver()`, and sysfs attributes such as `soft_connect`, `state`, `function`.
- Dependencies: Linux device model, bus/class registration, workqueues, DMA mapping, gadget core interfaces, and tracing (`trace.h`).
- Integration role: this is the central mediation layer between UDC implementations and gadget function drivers. Every controller driver in this subset plugs into these lifecycles, especially `udc_start/udc_stop`, pullup handling, reset notification, and request giveback.
- Risks: locking is split between `udc_lock` and per-UDC `connect_lock`, so drivers must follow the callback-suppression contract precisely. `soft_connect_store()` ignores return values from start/connect/disconnect/stop calls. The `USB_UDC_ATTR` macro appears wrong: it prints `gadget->name` with `"%d"` for boolean-like attributes (`is_otg`, `is_selfpowered`, etc.), which looks like a visible bug in sysfs output generation.
- Study notes: the most important path is `usb_add_gadget()` -> driver registration -> `gadget_bind_driver()` -> `usb_gadget_udc_start_locked()` -> pullup/connect control. For teardown, study the reverse order plus async-callback disabling.
