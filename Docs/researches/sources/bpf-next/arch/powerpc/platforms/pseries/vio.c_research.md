# Research: sources/bpf-next/arch/powerpc/platforms/pseries/vio.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/vio.c`
Provides the pseries VIO bus core, device registration, OF scanning, DMA/IOMMU setup, optional CMO entitlement accounting, and synchronous PFO `H_COP` support. Important symbols are `vio_bus_type`, `vio_register_device_node()`, the `vio_cmo_*` accounting path under `CONFIG_PPC_SMLPAR`, and `vio_h_cop_sync()`; risks include intricate entitlement bookkeeping, deliberate `BUG()`/`panic()` paths, and a suspicious timeout condition in `vio_h_cop_sync()` that appears to break while still before the deadline.
