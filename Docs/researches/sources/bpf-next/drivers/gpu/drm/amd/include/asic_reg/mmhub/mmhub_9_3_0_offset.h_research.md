# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_offset.h

Source group: `group-001500-146e33ada150`
Grouped report: `Docs/researches/groups/group-001500-146e33ada150_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_offset.h`

This header is a pure register map for the AMD MMHUB 9.3.0 block. It defines symbolic offsets and `*_BASE_IDX` selectors for MMIO/register access code; there are no functions, types, or logic here. The file is organized by hardware sub-block comments with base addresses, so consumers are expected to combine these per-register offsets with the block base and separate bitfield definitions elsewhere.

Important symbol groups:
- `mmDAGB0_*` and `mmDAGB1_*`: DAGB read/write client, VC, credit, pending-state, FIFO, and perf-counter registers. The duplicated `0`/`1` banks suggest two similar arbitration/bridge instances.
- `mmMMEA0_*` and `mmMMEA1_*`: DRAM and IO arbitration, client-to-group mapping, urgency/queuing, address normalization/decoding, SDP, ECC/EDC, DSM, and perf-counter registers. These names indicate a large share of memory-controller-facing MMHUB policy lives here.
- `mmPCTL*`: power/deepsleep and register-save engine control, including save ranges and exclusion sets.
- `mmMC_VM_MX_L1_*`, `mmATC_L2_*`, `mmVM_L2_*`: L1/L2 TLB, ATC, VM cache control/status, fault handling, parity/power/clock gating, and performance counters.
- `mmVM_CONTEXT*`, `mmVM_INVALIDATE_ENG*`, and `mmVM_CONTEXT*_PAGE_TABLE_*`: per-VMID context enablement plus invalidate engines, page-table base/start/end programming, and invalidate address ranges.
- `mmMC_VM_*`, `mmVM_IOMMU_*`, `mmVM_PCIE_ATS_*`: shared VM aperture, framebuffer location, MMIO apertures, IOMMU/ATS, SR-IOV VF offsets, and relocation/windowing controls.

Dependencies and integration role:
- Preprocessor-only dependency surface: consumers include this file to get numeric offsets.
- Practical use depends on other code providing register read/write helpers and bitfield masks/shifts; this file alone only names addresses.
- The naming and grouping show it sits at the ABI/tooling boundary between driver code and hardware programming: VM contexts, TLB invalidation, DRAM/IO arbitration, fault reporting, perf counters, and virtualization aperture setup all rely on these constants being exact.

Risks:
- These are hardware ABI constants, so any wrong value silently misprograms MMHUB state and can cause faults, hangs, bad translations, or broken performance telemetry.
- Offsets are relative within each commented address block, not standalone absolute addresses; misuse of the block base would target the wrong register.
- `*_BASE_IDX` is uniformly `0` in this view, so accessor frameworks that use indexed register banks must interpret that consistently.
- The file is highly repetitive across instances (`DAGB0/1`, `MMEA0/1`, many `VM_CONTEXT`/`INVALIDATE_ENG` registers), making copy/paste or generation drift a realistic maintenance hazard.

Study notes:
- Read this as a generated hardware interface table, not handwritten logic.
- The most operationally significant regions for driver behavior are the VM context/page-table and invalidate-engine ranges (`0x06c0` onward), VM L2 fault controls/status (`0x0680` onward), and shared VM aperture/location controls (`0x0810` onward).
- For reverse-mapping runtime behavior, pair these offsets with whichever source writes them, especially around TLB invalidation, page-table programming, fault handling, and power-gating flows.
