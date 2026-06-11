# Research: sources/bpf-next/arch/arm/include/asm/mach/map.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/mach/map.h`
Purpose: early static mapping description for ARM machine code. Important content is `struct map_desc`, extended memory type enum (`MT_UNCACHED`, `MT_ROM`, `MT_MEMORY_RW_SO`, etc.), and mapping APIs like `iotable_init()`, `create_mapping_late()`, `get_mem_type()`, and `ioremap_page()`. Depends on IO/memory type definitions and MMU config; this is how board code describes permanent VA mappings. Risks/study: `type` values above 3 are arch-private and must match the unseen mem-type table.
