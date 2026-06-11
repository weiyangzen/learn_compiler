# Research: sources/bpf-next/drivers/of/of_reserved_mem.c

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/of_reserved_mem.c`
- Purpose: early reservation, optional dynamic allocation, later initialization, and per-device assignment of `/reserved-memory` regions.
- Important symbols/config: `fdt_scan_reserved_mem()`, `fdt_scan_reserved_mem_late()`, `alloc_reserved_mem_array()`, `__reserved_mem_alloc_size()`, `fdt_init_reserved_mem_node()`, `of_reserved_mem_device_init_by_{idx,name}()`, `of_reserved_mem_lookup()`. Uses static `reserved_mem_array[MAX_RESERVED_REGIONS]`.
- Dependencies/integration: built on memblock, flat DT helpers, reserved-memory driver table `__reservedmem_of_table[]`, OF platform/resource APIs, and per-region `reserved_mem_ops`.
- Risks/study notes: dynamic allocations are deferred until all static `reg` reservations are handled to avoid collisions; overlap detection is post-sort and advisory via logs; failed region-specific init may free/clear reservations; device assignment bookkeeping uses a global list protected by a mutex.
