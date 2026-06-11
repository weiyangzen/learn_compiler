# Research: sources/bpf-next/kernel/resource.c

Source group: `group-003931-4d93e9280370`
Grouped report: `Docs/researches/groups/group-003931-4d93e9280370_research.md`

## `sources/bpf-next/kernel/resource.c`
- Purpose: core I/O port and iomem resource-tree manager. It defines the global roots `ioport_resource`, `iomem_resource`, `soft_reserve_resource`, maintains a parent/child/sibling interval tree under `resource_lock`, and exposes the main request/release/search/insert APIs.
- Important symbols: `__request_resource()`/`__release_resource()` are the tree mutation primitives; `find_next_res()`, `walk_*()` and `region_intersects()` implement range queries; `allocate_resource()`/`find_resource_space()` perform constrained gap search; `insert_resource*()` and `remove_resource()` support producer-side tree reshaping.
- Configuration and dependencies: `CONFIG_PROC_FS` adds `/proc/ioports` and `/proc/iomem`; `CONFIG_IO_STRICT_DEVMEM` enables `revoke_iomem()` via an internal pseudo-fs inode; `CONFIG_MEMORY_HOTREMOVE`, `CONFIG_MEMORY_HOTPLUG`, and `CONFIG_GET_FREE_REGION` add hotplug/split/merge/free-region helpers. The file depends heavily on `struct resource` semantics from `linux/ioport.h`.
- Integration role: this is infrastructure used by drivers, firmware parsers, `/dev/mem` policy, memory hotplug, and devres. It also parses boot params `reserve=` and `iomem=`.
- Risks and study notes: correctness depends on strict interval ordering and lock discipline around `resource_lock`; several paths manually handle inclusive-end arithmetic and overflow/underflow edges; descendant resources can change intersection classification (`__region_intersects()`), so the tree shape matters, not just top-level spans.
