# Research: sources/bpf-next/include/linux/io-mapping.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/io-mapping.h`
- Purpose: page-granular abstraction for temporarily or permanently mapping device memory, especially useful on constrained virtual-address systems.
- Important symbols/config: `struct io_mapping { base, size, prot, iomem }`; under `CONFIG_HAVE_ATOMIC_IOMAP`, `io_mapping_map_atomic_wc()`/`_local_wc()` use fixmap/local mapping primitives with preempt/pagefault suppression; fallback build permanently `ioremap_wc()`s the whole range and the atomic/local APIs become wrappers around that.
- Dependencies/integration/risks/study notes: depends on low-level iomap/page helpers plus `linux/io.h`; integration role is driver-side mapping of WC device apertures. Risks are offset bounds (`BUG_ON`), PREEMPT_RT differences (`migrate_disable()` vs `preempt_disable()`), and the fact that “atomic” APIs change behavior substantially between configs even though the interface stays the same.
