# Research: sources/bpf-next/drivers/usb/gadget/udc/pxa25x_udc.h

Source group: `group-003428-dd65599b731b`
Grouped report: `Docs/researches/groups/group-003428-dd65599b731b_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/pxa25x_udc.h`
- Purpose: companion declarations and debug helpers for the PXA25x UDC driver. It centralizes register-related constants not kept in the `.c` file, endpoint/request/device structs, FIFO sizes, EP0 state enum, and debug macros.
- Important symbols/configuration: `struct pxa25x_ep`, `struct pxa25x_request`, `struct pxa25x_udc`, `enum ep0_state`, FIFO size constants, `PXA_UDC_NUM_ENDPOINTS` selection via `CONFIG_USB_PXA25X_SMALL`, and errata-related register bits like `UDCCFR_AREN/ACM/MB1`.
- Dependencies: Linux USB gadget core types, clock/PHY/platform-data types referenced through struct members, and register macros defined in `pxa25x_udc.c` for debug dump helpers.
- Integration role: defines the in-memory ABI between the `.c` implementation pieces. The static global `the_controller` also lives here and is consumed by debug helpers and pullup code paths.
- Risks: debug helpers like `dump_udccr()`/`dump_udccs0()` reference register names as constants/macros rather than MMIO accessors, so they are only meaningful in the legacy build context assumed by this driver. The header exposes singleton global state, reinforcing non-reentrant design.
- Study notes: use this file to decode fields seen in the `.c` implementation. The bitfield flags in `struct pxa25x_udc` explain the driver’s compact state machine: `req_pending`, `req_std`, `req_config`, `active`, `suspended`, and `has_cfr` all drive visible control-path branches.
