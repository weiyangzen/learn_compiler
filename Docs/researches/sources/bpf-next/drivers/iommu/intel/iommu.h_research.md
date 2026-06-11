# Research: sources/bpf-next/drivers/iommu/intel/iommu.h

Source group: `group-002050-7aa4a58bb072`
Grouped report: `Docs/researches/groups/group-002050-7aa4a58bb072_research.md`

## `sources/bpf-next/drivers/iommu/intel/iommu.h`

Purpose: shared Intel VT-d private header. It defines MMIO register offsets, capability decoders, invalidation descriptor layouts, key driver data structures, inline helpers for context/page-table manipulation, and cross-file function contracts.

Important symbols/configuration:
- VT-d geometry/constants: `VTD_PAGE_*`, `VTD_STRIDE_SHIFT`, address-width helpers, `agaw_to_level()`, `width_to_agaw()`, `pfn_level_offset()`.
- Register map: `DMAR_*_REG` constants for version/capability/global command/status, root/context/IQ/IR/PRQ/perf/enhanced-command regions.
- Capability decoders: `cap_*`, `ecap_*`, `pcap_*`, plus mode predicates `sm_supported()`, `pasid_supported()`, `ssads_supported()`, `nested_supported()`.
- Invalidation encodings: `DMA_TLB_*`, `DMA_CCMD_*`, `QI_*`, `struct qi_desc`, `struct q_inval`, `qi_desc_*()` builders.
- Core structs:
  - `struct intel_iommu`: per-unit hardware/software state.
  - `struct dmar_domain`: driver-private domain with page-table union, attached-IOMMU xarray, device/PASID/cache-tag tracking, nested relationships.
  - `struct device_domain_info`: per-device VT-d state including ATS/PRI/PASID flags and debugfs link.
  - `struct dev_pasid_info`, `struct iommu_domain_info`, `struct cache_tag`, `struct iommu_pmu`.
- Context/root helpers: `context_set_*()`, `context_clear_present()`, `context_domain_id()`, `context_set_sm_*()`, copied-context bitmap helpers.
- Cross-file API surface: declarations for QI, domain attach/detach, cache-tag flushing, PRQ/page response, nested/SVA, debugfs, and capability queries.

Dependencies:
- Linux core headers for IOMMU, PCI, perf, xarray, IDA, generic page-table IOMMU backends, x86-specific DMAR/IO helpers.
- Function declarations assume companion implementation spread across `dmar.c`, `iommu.c`, PASID/SVM/cache-tag/perf files.

Integration role:
- This header is the ABI between the Intel VT-d driver source files. It centralizes hardware encoding/decoding so `dmar.c`, `iommu.c`, and debug/perf/PASID code share identical register and descriptor semantics.

Risks:
- Many helpers update packed hardware fields with plain OR/mask operations; misuse or failure to clear old bits can corrupt live entries.
- `IOMMU_WAIT_OP` panics on timeout, so incorrect conditions or broken hardware become fatal.
- Inline capability predicates drive major mode decisions; any bug here changes attach, invalidation, and page-table semantics across the driver.

Study notes:
- Treat this file as the glossary for the rest of the subsystem.
- The most useful anchors are `struct intel_iommu`, `struct dmar_domain`, the `cap_*` / `ecap_*` macros, and `qi_desc_*()` helpers.
- The comments around reserved domain IDs (`FLPT_DEFAULT_DID`, `IDA_START_DID`) explain an important policy split between first-level/pass-through and second-level/nested usage.
