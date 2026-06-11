# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_d.h

Source group: `group-001483-2b1f72ce559a`
Grouped report: `Docs/researches/groups/group-001483-2b1f72ce559a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_d.h`

Purpose: register-address map header for AMD GMC 8.2 hardware. It exports `#define` constants mapping symbolic MMIO register names to numeric offsets, so driver code can program memory controller, VM, hub, crossbar, arbitration, performance counters, ATC/ATS, power-gating, and writeback blocks without hardcoding literals.

Important symbols/configuration:
- Core memory-controller and VM setup: `mmMC_CONFIG`, `mmMC_SHARED_*`, `mmMC_VM_*`, `mmVM_*`.
- Arbitration / DRAM timing / fairness knobs: `mmMC_ARB_*`, including timing, credits, refresh, harsh bandwidth control, and grub priority registers.
- Hub / CITF / RPB / XPB / XBAR blocks: `mmMC_HUB_*`, `mmMC_CITF_*`, `mmMC_RPB_*`, `mmMC_XPB_*`, `mmMC_XBAR_*`; these suggest multiple internal request-routing and buffering stages.
- Address translation and ATS/IOMMU-facing control: `mmATC_*`, `mmVM_INVALIDATE_*`, protection-fault and aperture registers.
- Perf instrumentation: `*_PERFCOUNTER_LO/HI`, `*_PERFCOUNTER*_CFG`, `*_RSLT_CNTL`.
- Power-management / save-restore: `mmGMCON_*`, `mmMC_MEM_POWER_LS`.
- Multimedia writeback/MMCIF windows: repeated `mmMCIF_WB*` aliases for WB0/WB1/WB2 show per-instance register spacing.

Dependencies:
- Pure preprocessor header; no code or structs.
- Consumers must know the matching register field layouts from companion mask/shift headers and the correct ASIC generation. On its own, this file only gives offsets, not bit semantics.
- Depends on low-level register read/write helpers elsewhere in the driver stack.

Integration role:
- Serves as ABI-like hardware metadata between software and the GMC 8.2 register interface.
- Likely included by DRM/AMDGPU initialization, VM fault handling, memory training, clock/power management, and debug/perf code.
- Alias patterns such as `mmMCIF_WB_BUFMGR_SW_CONTROL` plus `WB0/WB1/WB2` variants help shared code target broadcast or per-instance paths.

Risks:
- High risk of silent misuse if included for the wrong ASIC family; offsets are generation-specific.
- Duplicate/alias names can hide whether code is touching a generic window or a specific instance.
- No type safety, range checking, or grouping; wrong register writes compile cleanly.
- Large flat namespace makes review difficult and increases copy/paste error risk in driver code.

Study notes:
- Read this as a hardware block inventory: `ARB`, `HUB`, `CITF`, `RPB`, `XPB/XBAR`, `ATC`, `VM`, `GMCON`, `MCIF_WB`.
- Track naming patterns: `CNTL`, `STATUS`, `DEBUG`, `CREDITS`, `RSLT`, `LOW/HIGH_ADDR`, `BASE/LIMIT`.
- The repeated VM and ATC fault/aperture registers are the most relevant for address translation flow; perfcounter groups are useful for observability paths.
- Because offsets are numeric contracts with hardware, treat this file as generated/spec-derived data rather than handwritten logic.
