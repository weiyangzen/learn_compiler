# Research: sources/bpf-next/drivers/misc/tifm_core.c

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/tifm_core.c`
- Purpose: core bus/framework for TI FlashMedia, providing adapter/device lifecycles, a custom bus type, driver binding, and shared utilities.
- Important symbols: `tifm_bus_type`, `tifm_adapter_class`, adapter IDR `tifm_adapter_idr`, exported helpers (`tifm_alloc_adapter`, `tifm_add_adapter`, `tifm_alloc_device`, `tifm_register_driver`, `tifm_queue_work`, DMA mapping wrappers).
- Core flow: init registers a freezable workqueue, the `tifm` bus, and the adapter class. Host drivers create adapters and register them; socket presence creates `tifm_dev` devices on the custom bus; media-specific tifm drivers match on `type`.
- Dependencies: generic device model, workqueues, IDR, PCI DMA helpers via parent device, and `linux/tifm.h`.
- Integration role: separates controller drivers from per-card protocol drivers. It gives socket devices names, uevents (`TIFM_CARD_TYPE=...`), sysfs type reporting, and consistent probe/remove/suspend/resume dispatch.
- Risks: `tifm_remove_adapter()` flushes the global workqueue before unregistering sockets, so long-running unrelated tifm work can delay teardown. Probe/remove manipulate device refs manually (`get_device`/`put_device`), making refcount discipline important.
- Study notes: understand three object layers: adapter (`tifm_adapter`), socket/card device (`tifm_dev`), and media driver (`tifm_driver`). The core itself has no hardware knowledge.
