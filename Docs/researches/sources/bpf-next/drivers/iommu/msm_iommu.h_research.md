# Research: sources/bpf-next/drivers/iommu/msm_iommu.h

Source group: `group-002054-acea5ef15cdd`
Grouped report: `Docs/researches/groups/group-002054-acea5ef15cdd_research.md`

## `sources/bpf-next/drivers/iommu/msm_iommu.h`
- Purpose: local hardware/software interface definitions for the MSM driver.
- Important symbols: `struct msm_iommu_dev` models one hardware instance with clocks, IRQ, context bitmap, and context/master lists; `struct msm_iommu_ctx_dev` models one client context bank and its MIDs.
- Configuration constants: cache/shareability attribute macros, `MAX_NUM_MIDS`, and `IOMMU_MAX_CBS` constrain driver-visible hardware limits.
- Integration role: included by `msm_iommu.c`; exposes the fault handler prototype and data structures used across the driver.
- Risks: comments describe `mids` as “terminated by -1”, but the visible implementation tracks `num_mids` instead; consumers should trust the code, not that comment. Limits are compile-time fixed and silently shape DT acceptance.
- Study notes: the header is small but defines the ownership model: one hardware node can host multiple context-bank descriptors associated with client devices.
