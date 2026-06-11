# Research: sources/bpf-next/drivers/xen/unpopulated-alloc.c

Source group: `group-003520-9cb1d2d359b8`
Grouped report: `Docs/researches/groups/group-003520-9cb1d2d359b8_research.md`

## `sources/bpf-next/drivers/xen/unpopulated-alloc.c`
- Purpose: allocates “unpopulated” pages for Xen by reserving physical address space, hot-adding it through `memremap_pages`, and maintaining a freelist of synthetic pages.
- Important symbols/configuration: global freelist `page_list`/`list_count`, `target_resource` selecting the resource tree to allocate from, `xen_unpopulated_pages` initdata, and weak hook `arch_xen_unpopulated_init()` for architecture-specific resource selection.
- Dependencies/integration: depends on memory-hotplug APIs, `dev_pagemap`, Xen balloon/P2M helpers, and optional PVMMU handling that writes `INVALID_P2M_ENTRY` before page-table construction.
- Risks: failure handling is subtle because it spans resource allocation, temporary `iomem_resource` reservation, page-table expectations, and freelist construction. The code stores the freelist pointer in `page->zone_device_data`, so consumers must treat these pages consistently.
- Study notes: `fill_list()` is the core allocator and also explains the design: reserve address space, memremap it as device memory, then harvest `struct page`s into a private cache. If no suitable resource exists, allocation falls back to ballooned pages.
