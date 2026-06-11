# Research: sources/bpf-next/include/linux/memory_hotplug.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/memory_hotplug.h`
Provides the low-level memory hotplug/remove API surface. Important symbols are `enum mmop`, hotplug flags `mhp_t` (`MHP_MERGE_RESOURCE`, `MHP_MEMMAP_ON_MEMORY`, `MHP_NID_IS_MGID`), `struct mhp_params`, zone span locking helpers, add/remove/online/offline functions, node-lock helpers, and pgdat resize primitives.
Dependencies are MM zones, notifiers, spinlocks, sparsemem/vmemmap concepts, and multiple configs (`CONFIG_MEMORY_HOTPLUG`, `CONFIG_MEMORY_HOTREMOVE`, `CONFIG_ARCH_HAS_ADD_PAGES`). Integration role is the control plane under `memory.h`; major risks are architecture/config specialization, required lock ordering for zone resizing, and the semantic difference between adding physical pages, creating linear mappings, and onlining them into a zone.
