# Research: sources/bpf-next/drivers/usb/gadget/legacy/hid.c

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/hid.c`
- Purpose: legacy HID composite gadget that instantiates one or more HID functions described by platform data.
- Important symbols: `struct hidg_func_node` list, `hidg_plat_driver_probe()`/`remove()`, `hid_bind()`, `do_config()`; each node carries a `hidg_func_descriptor` copied into `struct f_hid_opts`.
- Dependencies/integration: depends on platform devices named `"hidg"` to supply HID report descriptors; obtains `"hid"` function instances for each registered node, then adds them all to one composite configuration.
- Risks: probe/remove manage a global list, so all HID functions are process-global; absence of platform data yields `-ENODEV`; cleanup on partial failure iterates by position and must match prior successful allocations.
- Study notes: unlike most legacy frontends, this one is data-driven by platform devices rather than module parameters, making platform data the effective ABI for defining HID reports.
