# Research: sources/bpf-next/drivers/mcb/mcb-core.c

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/mcb/mcb-core.c`
- Core MCB bus implementation. It registers `bus_type mcb`, matches `mcb_driver` tables against `mcb_device.id`, manages carrier bus objects and child device objects, and exports the public registration/resource API.
- Key symbols: `__mcb_register_driver()`, `mcb_alloc_bus()`, `mcb_device_register()`, `mcb_release_bus()`, `mcb_get_resource()`, `mcb_request_mem()`, and `mcb_get_irq()`. Carrier sysfs attributes expose parsed FPGA header metadata (`revision`, `model`, `minor`, `name`).
- Risks/study notes: `mcb_devices_unregister()` and `mcb_bus_add_devices()` iterate `bus->dev.bus` globally via `bus_for_each_dev()` and do not filter to a specific carrier bus instance, so the visible code suggests cross-bus attach/unregister side effects; probe/remove intentionally pin the parent carrier driver module while a child driver is bound.
