# Research: sources/bpf-next/arch/x86/events/amd/iommu.h

Source group: `group-000907-9eb5afb9dc6d`
Grouped report: `Docs/researches/groups/group-000907-9eb5afb9dc6d_research.md`

## `sources/bpf-next/arch/x86/events/amd/iommu.h`
- Purpose: small hardware-definition header for AMD IOMMU perf counters.
- Important symbols:
  - Register offsets: `IOMMU_PC_COUNTER_REG`, `IOMMU_PC_COUNTER_SRC_REG`, `IOMMU_PC_PASID_MATCH_REG`, `IOMMU_PC_DOMID_MATCH_REG`, `IOMMU_PC_DEVID_MATCH_REG`, `IOMMU_PC_COUNTER_REPORT_REG`.
  - Limits: `PC_MAX_SPEC_BNKS` and `PC_MAX_SPEC_CNTRS`.
- Dependencies/integration:
  - Included by `iommu.c`; the offsets are consumed by `amd_iommu_pc_set_reg()` / `get_reg()` calls there.
- Risks:
  - This header only encodes register indices and spec maxima; any mismatch with actual hardware layout propagates directly into PMU programming.
- Study notes:
  - Treat it as the ABI map between perf event fields and the IOMMU MMIO register file.
