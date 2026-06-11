# Research: sources/bpf-next/mm/memremap.c

Source group: `group-004009-d72019666813`
Grouped report: `Docs/researches/groups/group-004009-d72019666813_research.md`

## `sources/bpf-next/mm/memremap.c`
- Purpose: maps device-managed physical memory ranges into the kernel with backing `struct page` metadata, primarily for persistent memory and `ZONE_DEVICE` use cases, and tears those mappings down safely.
- Important symbols/configuration: global `pgmap_array` xarray indexes active `dev_pagemap` ranges by PFN; `memremap_pages()` / `devm_memremap_pages()` perform setup, `memunmap_pages()` performs teardown; `pagemap_range()` is the main per-range bring-up routine; `get_dev_pagemap()` is the runtime lookup/ref acquisition helper; `zone_device_page_init()` and `free_zone_device_folio()` initialize/free zone-device folios.
- Dependencies: uses memory hotplug machinery (`mem_hotplug_begin`, `add_pages`, `arch_add_memory`, `remove_pfn_range_from_zone`), KASAN shadow management, xarray/RCU/percpu_ref lifetime control, region/resource conflict checks, and device-memory type-specific operations from `struct dev_pagemap_ops`.
- Integration role: bridges device memory into normal MM structures by reserving PFN ownership, creating linear mappings when applicable, attaching ranges to `ZONE_DEVICE`, initializing memmaps, and maintaining liveness through `pgmap->ref`. It supports multiple memory types including private, coherent, FS DAX, generic, and PCI P2PDMA with differing mapping/free semantics.
- Risks: strict validation is required around conflicting PFN ranges, system RAM overlap, altmap usage, and supported type/ops combinations; teardown depends on proper percpu_ref draining before unmapping; private memory intentionally skips linear mapping, so callers must match semantics to type; `zone_device_page_init()` assumes pages are fully under pgmap control and warns if refcounts or zone-device state are inconsistent.
- Study notes: `pagemap_range()` is the best single function to study because it shows validation, xarray registration, pfnmap tracking, hotplug add, zone assignment, and final memmap initialization; contrast `MEMORY_DEVICE_PRIVATE` against other types to see when `add_pages()` is used instead of `arch_add_memory()`.
