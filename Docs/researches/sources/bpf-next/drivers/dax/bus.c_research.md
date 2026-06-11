# Research: sources/bpf-next/drivers/dax/bus.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dax/bus.c`
- Core DAX bus and dynamic region/device management implementation. Handles bus matching, region allocation, dynamic devdax creation/deletion/resizing, mapping child devices, and sysfs control surfaces.
- Important symbols: global `dax_region_rwsem` / `dax_dev_rwsem`, `alloc_dax_region()`, `devm_create_dev_dax()`, `kill_dev_dax()`, `dax_pgoff_to_phys()`, and extensive sysfs attrs like region `create/delete/seed/available_size` and device `size/mapping/align/memmap_on_memory`.
- Dependencies / integration: depends on `dax-private.h` internal structs and exports region/device services used by PMEM, HMEM, CXL, kmem, and device/fsdev drivers.
- Risks / study notes: locking is central; region and device reconfiguration paths combine device locks, rwsems, resource trees, devres actions, and ida lifetimes. Dynamic region semantics differ sharply from static ones. Many user-visible sysfs mutation paths fail if the device is bound or resource layout prevents preserving `pgoff` ordering.
