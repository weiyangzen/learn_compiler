# Research: sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu-qcom-debug.c

Source group: `group-002048-eb3061fdec5d`
Grouped report: `Docs/researches/groups/group-002048-eb3061fdec5d_research.md`

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu-qcom-debug.c`
- Purpose: Qualcomm debug-side extension for Arm SMMU, mainly to diagnose TLB sync deadlocks and enrich context-fault handling with TBU/ATOS-based hardware translation checks.
- Important symbols/config: `struct qcom_tbu`, global `tbu_list`, `atos_lock`, `qcom_smmu_tlb_sync_debug()`, `qcom_tbu_halt()/resume()`, `qcom_tbu_trigger_atos()`, `qcom_iova_to_phys()`, `qcom_smmu_context_fault()`, `qcom_tbu_probe()`. Most register programming is via `DEBUG_*` constants and `TBU_DBG_TIMEOUT_US`.
- Dependencies: core Arm SMMU helpers from `arm-smmu.h`, Qualcomm extension metadata from `arm-smmu-qcom.h`, SCM register reads (`qcom_scm_io_readl`), clocks/interconnect votes, io-pgtable TLB flush helpers, DT phandles for `"qcom,stream-id-range"`.
- Integration role: hooked from the Qualcomm impl for threaded context-fault handling and post-timeout TLB diagnostics; `qcom_tbu_probe()` populates a side registry of TBUs matched later by stream ID and parent SMMU DT node.
- Risks: global mutable TBU registry and ATOS serialization are coarse-grained; debug flows temporarily disable fault reporting and halt the bus; the function `qcom_iova_to_phys()` returns `phys_addr_t` but propagates some negative error codes directly; behavior depends on debug config and TBU DT nodes being present.
- Study notes: the interesting path is `qcom_smmu_context_fault()` -> software walk -> optional ATOS verification -> special `-EBUSY/-EAGAIN` stall handling; `halt_count` is a nested halt reference count, not just a boolean.
