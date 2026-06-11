# Research: sources/bpf-next/include/linux/io.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/io.h`
- Purpose: common high-level I/O remap/memremap declarations and managed-resource wrappers over arch `asm/io.h`.
- Important symbols/config: copy helpers `__ioread32_copy`, `__iowrite32_copy`, `__iowrite64_copy`; `devm_ioremap*`, `devm_memremap`, `pci_remap_cfgspace`; WC/memtype helpers `arch_phys_wc_add`, `arch_io_reserve_memtype_wc`; `MEMREMAP_*` flags and `range_is_allowed()` under `CONFIG_STRICT_DEVMEM`.
- Dependencies/integration/risks/study notes: integrates architecture I/O primitives with device-managed lifetimes and MMU/no-MMU differences. Several APIs are feature-gated (`CONFIG_MMU`, `CONFIG_HAS_IOPORT_MAP`, `CONFIG_PCI`, `CONFIG_STRICT_DEVMEM`), often degrading to `NULL`/no-op. Study the comments around non-posted PCI config mappings and memory-type tracking; those indicate subtle ordering/caching requirements.
