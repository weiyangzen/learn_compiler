# Research: sources/bpf-next/kernel/iomem.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/iomem.c`
Generic “safe RAM-like mapping” helpers: `memremap()` chooses WB/WT/WC mappings, prefers direct-map `__va()` for valid lowmem RAM via `try_ram_remap()`, rejects mixed ranges or aliasing RAM with non-WB mappings, and `memunmap()` only calls `iounmap()` for actual ioremap addresses. Managed wrappers `devm_memremap()` / `devm_memunmap()` hook into device resource management. Integration depends on MM/resource classification and arch overrides (`arch_memremap_wb`, `arch_memremap_can_ram_remap`); risk centers on cacheability correctness and accidental RAM alias mappings.
