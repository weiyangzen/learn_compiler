# Research: sources/bpf-next/lib/devres.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/devres.c`
- Purpose: managed-resource helpers for MMIO/IO-port mappings and cache/memtype reservations.
- Important symbols: `devm_ioremap*`, `devm_iounmap`, `devm_ioremap_resource*`, `devm_of_iomap`, `devm_ioport_map/unmap`, `devm_arch_phys_wc_add`, `devm_arch_io_reserve_memtype_wc`, plus internal release/match callbacks and `enum devm_ioremap_type`.
- Dependencies/configuration: depends on generic devres, IO mapping APIs, DT address translation, and optional `CONFIG_HAS_IOPORT_MAP`; uses `dev_err_probe()` and `IOMEM_ERR_PTR()` error-style returns.
- Integration role: wraps acquire/map/unmap lifetimes in device-managed storage so teardown happens automatically on detach; resource variants also request/release memory regions around ioremap.
- Risks/study notes: `devm_of_iomap()` is explicitly not a drop-in for `of_iomap()` because it enforces region ownership and can fail with `-EBUSY` on shared mappings; resource type and `IORESOURCE_MEM_NONPOSTED` flags affect mapping mode.
