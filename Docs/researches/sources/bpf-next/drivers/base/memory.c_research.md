# Research: sources/bpf-next/drivers/base/memory.c

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/memory.c`
- Purpose: core `/sys/devices/system/memory` implementation for sparse-memory hotplug. It models memory blocks as `struct device`s, exposes sysfs controls, and tracks optional `memory_group`s.
- Important symbols/config: `memory_subsys`, `memory_blocks`/`memory_groups` xarrays, `sections_per_block`, `memory_block_size_bytes()` (`__weak`), `memory_block_online()` / `memory_block_offline()`, `create_memory_block_devices()`, `memory_dev_init()`. Heavy feature gating around `CONFIG_MEMORY_HOTPLUG`, `CONFIG_MEMORY_HOTREMOVE`, `CONFIG_MEMORY_FAILURE`, `CONFIG_ARCH_MEMORY_PROBE`, `CONFIG_NUMA`, `CONFIG_CRASH_HOTPLUG`.
- Dependencies/integration: relies on MM hotplug helpers such as `online_pages()`, `offline_pages()`, `zone_for_pfn_range()`, `mhp_*memmap_on_memory()`, and node integration via `unregister_memory_block_under_nodes()` / `memory_block_add_nid_early()`. Sysfs attributes drive `device_online()` / `device_offline()`.
- Risks: hotplug ordering and accounting are delicate. `altmap` handling changes vmemmap accounting; multi-zone or multi-node blocks intentionally disable safe offlining (`mem->zone == NULL`); rollback paths in block creation/removal and state changes are easy regression points. `find_memory_block_by_id()` takes a device reference, so callers must `put_device()`.
- Study notes: read this with `include/linux/memory.h`, `mm/memory_hotplug*`, and node sysfs code. Pay attention to state transitions (`MEM_OFFLINE`, `MEM_GOING_OFFLINE`, `MEM_ONLINE`) and to the distinction between early-boot memory block discovery and later hotplug-created blocks.
