# Research: sources/bpf-next/drivers/mtd/hyperbus/hyperbus-core.c

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/hyperbus/hyperbus-core.c`
- Purpose: Generic HyperBus framework that adapts a controller-provided mapped device into an MTD CFI probe target.
- Important symbols: `hyperbus_register_device()` validates controller/device/node fields, enforces `"cypress,hyperflash"` compatibility, wires `map_info` callbacks from `hyperbus_ops`, optionally runs controller calibration, probes via `do_map_probe("cfi_probe", ...)`, and registers the resulting MTD; `hyperbus_unregister_device()` unregisters and destroys the map.
- Dependencies: MTD map/CFI infrastructure, OF compatibility, controller-provided `hyperbus_ops`.
- Integration role: Central abstraction point between controller drivers and HyperFlash CFI probing.
- Risks/study notes: calibration success is treated as nonzero return, which is unusual but consistent with a probe-style predicate; only HyperFlash is supported here, not generic HyperRAM or other HyperBus devices.
