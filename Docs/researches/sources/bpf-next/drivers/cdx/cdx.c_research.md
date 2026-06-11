# Research: sources/bpf-next/drivers/cdx/cdx.c

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdx/cdx.c`
- Purpose: generic CDX bus implementation: device matching, registration, sysfs/debugfs exposure, DMA/IOMMU setup, controller registration, and bus-wide rescan/reset behavior.
- Important symbols: exported bus type `cdx_bus_type`; device lifecycle helpers `cdx_device_add()`, `cdx_bus_add()`, `cdx_register_controller()`, `cdx_unregister_controller()`, `cdx_dev_reset()`; matching helpers `cdx_match_one_device()` / `cdx_match_id()`; sysfs attrs `remove`, `reset`, `driver_override`, `enable`, `modalias`; resource mmap path `cdx_mmap_resource()`.
- Dependencies: Linux driver core, OF/DMA/IOMMU APIs, `linux/cdx/cdx_bus.h`, debugfs, sysfs bin attributes, controller callbacks through `struct cdx_ops`.
- Integration role: the controller side enumerates buses/devices and calls into `cdx_bus_add()` / `cdx_device_add()`, while downstream CDX drivers bind via `cdx_bus_type` and ID tables.
- Risks: `compat_node_name`-based rescan walks DT compatible nodes globally; `cdx_unregister_devices()` resets/removes everything on the bus type, not per-controller; `driver_override_show()` emits `%s` without guarding NULL visibly; resource mmap relies on firmware-provided MMIO resources and only checks exclusivity/size.
- Study notes: the main architecture split is controller-specific discovery/configuration callbacks vs bus-generic Linux device management; trace `cdx_register_controller()` -> `ops->scan()` -> `cdx_bus_add()` / `cdx_device_add()`.
