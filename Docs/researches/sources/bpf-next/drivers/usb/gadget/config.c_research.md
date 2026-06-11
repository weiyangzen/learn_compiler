# Research: sources/bpf-next/drivers/usb/gadget/config.c

Source group: `group-003414-944ec911fc6f`
Grouped report: `Docs/researches/groups/group-003414-944ec911fc6f_research.md`

## `sources/bpf-next/drivers/usb/gadget/config.c`
- Purpose: small utility layer for building/copying USB descriptor vectors and OTG descriptors for gadget functions.
- Important symbols: `usb_descriptor_fillbuf()` serializes a NULL-terminated descriptor pointer array into a buffer; `usb_copy_descriptors()` deep-copies a descriptor vector; `usb_assign_descriptors()` installs FS/HS/SS/SSP descriptor copies on a `usb_function`, with SSP defaulting to SS; `usb_free_all_descriptors()` releases them; `usb_otg_descriptor_alloc()` and `usb_otg_descriptor_init()` allocate/fill OTG 1.x or 2.0 descriptors based on `gadget->otg_caps`.
- Dependencies/configuration: depends on `linux/usb/ch9.h`, `linux/usb/composite.h`, `linux/usb/otg.h`. Consumers are expected to free copied descriptors through `usb_free_all_descriptors()`.
- Integration role: function drivers use `usb_assign_descriptors()` during `bind()` after autoconfiguring endpoints. `composite.c` later consumes those copied vectors when building configuration descriptors or configuring endpoints for a speed.
- Risks: `usb_copy_descriptors()` assumes every source descriptor has a valid `bLength`; bad input corrupts copy layout. `usb_assign_descriptors()` is all-or-nothing and frees all speed descriptors on any allocation failure.
- Study notes: SSP fallback to SS is deliberate ABI/runtime behavior, preventing NULL descriptor paths for SS-capable configs on SSP-capable links.
