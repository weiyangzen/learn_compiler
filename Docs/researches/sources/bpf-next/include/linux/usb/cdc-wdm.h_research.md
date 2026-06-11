# Research: sources/bpf-next/include/linux/usb/cdc-wdm.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/usb/cdc-wdm.h`
Purpose: registration API for the CDC WDM subdriver. Important symbol is `usb_cdc_wdm_register()`, which binds a USB interface plus endpoint, buffer sizing, WWAN port type, and a power-management callback to the WDM driver and returns a `struct usb_driver *`. Dependencies include WWAN abstractions and the UAPI WDM definitions. Study note: the header exposes only the binding seam; lifecycle and data-plane behavior are elsewhere.
