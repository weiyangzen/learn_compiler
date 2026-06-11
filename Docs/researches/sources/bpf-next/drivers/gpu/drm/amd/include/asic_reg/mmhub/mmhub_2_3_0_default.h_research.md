# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_default.h

Source group: `group-001491-b44dcc512bea`
Grouped report: `Docs/researches/groups/group-001491-b44dcc512bea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_default.h`

Purpose: this header is a data-only register-default table for AMD `mmhub` IP version `2.3.0`. It defines reset/default values as preprocessor macros, grouped by hardware `addressBlock` comments. There are no functions, structs, or logic; its role is to give driver code a canonical expected value set for MMHUB blocks during init, reset handling, debug, or register programming validation.

Important symbols/configuration: every symbol is a `#define ..._DEFAULT` constant. The largest clusters are:
- `mmDAGB0_*_DEFAULT`: DAGB read/write client, burst/lazy timers, credit control, VC control, FIFO/fullness, perf counters.
- `mmMMEA0_*_DEFAULT`: memory/IO arbitration and address decode defaults, including DRAM/IO client-to-group maps, priority/urgency tuning, address normalization/decoding, SDP arbitration, EDC/DSM, misc clocking.
- `mmPCTL_*_DEFAULT`: power/deepsleep and register-save control for MMHUB/UTCL2 slices.
- `mmMMMC_VM_MX_L1_*`, `mmMMVM_L2_*`, `mmMM_ATC_L2_*`, `mmMML2TLB_*`: L1/L2 TLB, ATC, VM, invalidate engine, perf counter, fault-status, and page-table related defaults.
- `mmMMMC_VM_*`, `mmMMVM_PCIE_ATS_*`, `mmMMVM_IOMMU_*`: PF/VF shared virtualization, FB aperture, IOMMU, ATS, MARC relocation/windowing defaults.

Dependencies: this file is only useful alongside matching register address/name headers and MMHUB driver code that reads/writes these registers. The naming convention implies coupling to a specific ASIC generation and to code that knows the bitfield layout elsewhere. On its own, the hex literals are opaque.

Integration role: this is effectively ABI-adjacent hardware description data for the DRM AMDGPU register layer. It likely supports low-level bring-up, reset defaults, perf/debug tooling, VM fault handling, memory-controller configuration, and virtualization context setup. The `addressBlock` partitioning mirrors hardware sub-block boundaries, which is useful when correlating init code or debug dumps with specific MMHUB functional areas.

Risks:
- Raw hex defaults have no inline bitfield meaning, so misuse is easy without companion field definitions.
- The file is highly repetitive and likely generated; manual edits would be error-prone.
- Version skew is a major risk: using `2_3_0` defaults with another MMHUB revision could silently misprogram hardware.
- Many defaults are zero, which may mean “disabled/uninitialized” rather than safe runtime state; consumers must know when defaults are only reset-state references.

Study notes: read this file by block, not linearly. Start with `mmDAGB0` for transaction flow control, `mmMMEA0` for DRAM/IO arbitration and address decode, `mmPCTL` for power-state/save-restore behavior, then VM-related blocks (`L1 TLS`, `ATC L2`, `MMVM_L2`, page-table contexts, invalidate engines). Repeated patterns such as `PERFCOUNTER*_CFG_DEFAULT`, `*_STATUS_DEFAULT`, and `*_PAGE_TABLE_*_DEFAULT` indicate standardized register families across MMHUB subunits.
