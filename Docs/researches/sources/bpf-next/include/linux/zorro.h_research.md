# Research: sources/bpf-next/include/linux/zorro.h

Source group: `group-003824-6ed8a4e44876`
Grouped report: `Docs/researches/groups/group-003824-6ed8a4e44876_research.md`

## `sources/bpf-next/include/linux/zorro.h`
- Purpose: Linux kernel bus definitions for Amiga Zorro AutoConfig devices and drivers.
- Important symbols: `struct zorro_dev` models a discovered device with ROM info, ID, generic `device`, slot addressing, name, and resource; `struct zorro_driver` wraps match table, `probe`/`remove`, and embedded `device_driver`.
- Discovery/registration: extern globals `zorro_num_autocon`, `zorro_autocon`, and `zorro_autocon_init[]` expose boot-discovered devices; APIs include `zorro_register_driver()`, `zorro_unregister_driver()`, and `zorro_find_device()`. `zorro_for_each_dev()` iterates the discovered device array.
- Resource helpers: `zorro_resource_*` macros expose the backing `resource`; `zorro_request_device()` / `zorro_release_device()` wrap `request_mem_region` / `release_mem_region`.
- Driver-data integration: `zorro_get_drvdata()` / `zorro_set_drvdata()` are thin wrappers over the generic device helpers.
- Architecture dependencies: includes UAPI Zorro definitions plus `<asm/zorro.h>`, so this header is architecture/bus specific rather than generic driver-core code.
- Risks: some data is explicitly temporary (`zorro_dev_init` only until `initmem` is freed). The remove callback may be NULL for non-hotplug drivers. Resource management is manual; drivers must pair request/release correctly.
- Study notes: this header shows a classic Linux bus wrapper pattern: architecture-specific enumeration feeding into generic `struct device` / `struct device_driver` integration.
