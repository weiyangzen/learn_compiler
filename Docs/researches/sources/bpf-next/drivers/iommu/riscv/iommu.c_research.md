# Research: sources/bpf-next/drivers/iommu/riscv/iommu.c

Source group: `group-002055-1880287c6ed9`
Grouped report: `Docs/researches/groups/group-002055-1880287c6ed9_research.md`

## `sources/bpf-next/drivers/iommu/riscv/iommu.c`
- Purpose: main RISC-V IOMMU implementation: queue management, command/fault handling, device-directory allocation, IOMMU core domain ops, generic page-table integration, and device attach/invalidation sequencing.
- Important symbols: queue helpers `riscv_iommu_queue_alloc/enable/disable/send/wait`, DDTP management `riscv_iommu_iodir_alloc/set_mode`, bond/invalidation logic `riscv_iommu_bond_link/unlink`, `riscv_iommu_iotlb_inval`, domain alloc/attach functions, `riscv_iommu_probe_device`, `riscv_iommu_init/remove/disable`.
- Configuration and behavior: uses `GENERIC_PT` via `pt_iommu_riscv_64_*`; allocates PSCIDs from a global `ida`; currently enables command and fault queues only, not page-request queue; chooses highest supported first-stage page-table mode from SV39/SV48/SV57.
- Dependencies: strongly coupled to `iommu-bits.h` encodings and `iommu.h` device/queue structs; uses ACPI RIMT registration, Linux generic PT namespace, RCU, atomics, and DMA/MMIO barriers.
- Integration role: common engine behind both PCI and platform transports; transport files populate registers/IRQs, then this file brings up DDTP, queues, sysfs, iommu core registration, and per-device context programming.
- Risks: queue submission uses local IRQ disabling plus atomic shadow indices but no lock, so correctness depends on the carefully ordered producer/tail protocol; `riscv_iommu_queue_alloc()` may map fixed queue memory with `devm_ioremap` or allocate normal pages, so queue access semantics vary; device-context invalidation flow is intentionally best-effort and several comments note missing future work for SVA/PASID/second-stage support.
- Study notes: the most important design idea is the `bond` list, which groups attached devices by IOMMU so invalidations are sent once per IOMMU per PSCID rather than once per device; range invalidation is currently approximated by page-wise commands for small ranges and whole-PSCID invalidation for larger ones.
