# Research: sources/bpf-next/include/linux/of.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/of.h`
- Core Open Firmware / device tree interface. Defines the in-memory tree model (`struct device_node`, `struct property`), phandle argument containers, iterator helpers, overlay/change-set metadata, and the public lookup/property-reading API used by DT-aware subsystems.
- Important symbols/config: `CONFIG_OF` gates the real API vs stubbed no-op/error-return inlines; `CONFIG_OF_DYNAMIC` adds refcounting and live-tree mutation; `CONFIG_OF_KOBJ`, `CONFIG_OF_OVERLAY`, `CONFIG_OF_NUMA`, `CONFIG_OF_PROMTREE`, and arch guards (`CONFIG_SPARC`) change struct layout and available helpers. The `DEFINE_FREE(device_node, ...)` hook plus scoped iteration macros show newer cleanup-based lifetime management.
- Dependencies/integration: depends on `fwnode` abstraction, kobjects, property helpers, endianness helpers, and `of_device_id` matching. This header is the hub that `of_address`, `of_irq`, `of_graph`, `of_platform`, reserved memory, clocks, DMA, and bus-specific helpers build on.
- Risks/study notes: callers must respect `of_node_get()/of_node_put()` ownership, especially with iterator macros that may return referenced nodes. Many helpers silently become stubs when `CONFIG_OF=n`, so code must tolerate `NULL`, `-ENOSYS`, or false returns. Study the phandle parsing family, overlay/change-set API, and the distinction between compile-time stubs and live-tree mutation paths.
