# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h/chunk-30d73a404cc3-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h/chunk-30d73a404cc3-00002-of-00003_research.md` |
| 3 | 524288-759287 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h/chunk-30d73a404cc3-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-30d73a404cc3-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for MMHUB 4.1.0, specifically the `mmhub_dagb_dagbdec` address block. It contains only preprocessor constants: `*_SHIFT` and `*_MASK` macros used to encode/decode fields inside 32-bit MMIO registers. There are no functions, structs, enums, or runtime logic in the visible portion.

Important symbol families:

- `DAGB0_RDCLI0` through `DAGB0_RDCLI23`: per-read-client arbitration/bandwidth fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI23`: matching per-write-client fields with the same bit layout as read clients.
- `DAGB0_RD_CNTL`, `DAGB0_WR_CNTL`: global read/write DAGB bandwidth window and round-robin controls.
- `DAGB0_*_IO_CNTL`, `DAGB0_*_GMI_CNTL`: priority override controls for IO and GMI paths.
- `DAGB0_*_ADDR_DAGB`, `DAGB0_WR_DATA_DAGB`: DAGB enable, jump-ahead, self-init, and identity fields.
- `DAGB0_*_CGTT_CLK_CTRL`: clock-gating/light-sleep control fields including delays, hysteresis, disable bits, and busy override.
- `DAGB0_*_MAX_BURST*` and `DAGB0_*_LAZY_TIMER*`: packed 4-bit per-client configuration for clients `0-23`.
- `DAGB0_*_VC*_CNTL`, `DAGB0_*_IO_VC_CNTL`, `DAGB0_*_GMI_VC_CNTL`: virtual-channel bandwidth, credit, and outstanding request controls.
- `DAGB0_*_TLB_CREDIT`: packed TLB credit fields for `TLB0-TLB5`.
- Pending/status registers such as `DAGB0_RDCLI_*_PENDING`, `DAGB0_WRCLI_*_PENDING`, FIFO fullness/emptiness, and credit fullness masks.
- Performance counter definitions: `DAGB0_PERFCOUNTER_LO`, `HI`, `PERFCOUNTER0_CFG` through `2_CFG`, and `PERFCOUNTER_RSLT_CNTL`.
- SDP-related controls: `DAGB0_SDP_*` for bandwidth, priority override, VC mapping, credits, reserves, request controls, arbitration, latency sampling, and error status.
- Fatal error capture fields: `DAGB0_FATAL_ERROR_STATUS0` through `STATUS4` plus `DAGB0_FATAL_ERROR_CLEAR`.

Dependencies are implicit: this header is meant to be included by AMD DRM/MMHUB driver code together with companion register-offset headers. The macros provide field masks and shifts but not register addresses, access helpers, or type safety. Integration likely depends on common AMD register helper patterns that combine masks/shifts with read-modify-write operations, but those helpers are not visible in this chunk.

Risks and sharp edges:

- This is hardware ABI data. Incorrect masks or shifts can misprogram MMHUB arbitration, bandwidth limits, clock gating, SDP routing, or error handling.
- Some fields have `SHIFT` definitions without visible matching `MASK` definitions in this chunk, for example `DAGB0_RDCLI_ASK2DF_PENDING__NUM__SHIFT` and several fields in `DAGB0_WR_CNTL_MISC`, `DAGB0_SDP_ERR_STATUS`, `DAGB0_SDP_REQ_CNTL`, and `DAGB0_FATAL_ERROR_STATUS4`. That may be intentional, generated omission, or completed later outside the visible excerpt.
- Many repeated client macros share identical layouts. Copy-generation errors would be hard to spot manually because names differ only by client index.
- Masks use `L` suffix constants. Call sites should treat these as register-width values and avoid signed-width surprises in wider expressions.
- The chunk ends mid-definition at `DAGB1_RDCLI0__URG_HIGH__SHIFT`, so the DAGB1 section is incomplete in this view.

Study notes: read this file as a register map, not as executable code. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; values are intended for bit extraction as `(reg & MASK) >> SHIFT` or for composition as `(value << SHIFT) & MASK`. The visible structure shows a complete DAGB0 read/write path configuration surface, followed by the start of DAGB1, suggesting duplicated register layouts across DAGB instances.

### Chunk 2: `chunk-30d73a404cc3-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h`

This chunk is a register bitfield definition header for AMDGPU MMHUB 4.1.0. It contains C preprocessor constants for hardware register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible content is data-only: no functions, structs, includes, or executable logic.

Important visible register groups:

- `DAGB1_RDCLI0` through `DAGB1_RDCLI23`: per-read-client arbitration/bandwidth controls. Each client has repeated fields for `VIRT_CHAN`, TLB credit checking, urgency thresholds, max/min bandwidth enable/value, OSD limiter enable, and max OSD.
- `DAGB1_RD_*`: read-side global controls, IO/GMI priority overrides, DAGB enable/jump/self-init identity controls, clock-gating controls, per-client max burst/lazy timer tables, virtual-channel controls, TLB credits, pending/busy bitmaps, FIFO/credit status, and performance counters.
- `DAGB1_SDP_*`: SDP read bandwidth, priority override, VC mapping, enable, credits, tag/VC credit reservations, request behavior, misc link-manager behavior, arbitration, clock gating, and latency sampling controls.
- `PCTL_*`: MMHUB power-control/deepsleep/register-engine definitions. This includes global power/deepsleep policy, DS0-DS16 bitmaps, per-slice busy/deepsleep config for slice 0 and 1, register-engine RAM index/data/execute controls, save-range/exclusion register ranges, status, perf counters, and reserved debug-style fields.
- `MMMC_VM_*` / `MMUTCL2_*`: shared MMVM/MMUTCL2 PF decode registers for MMIO aperture, DRAM/TOM, framebuffer offset, system aperture defaults, steering, virtual reset, cacheable/local memory apertures, clock gating, active VF/PF identity, harvest/fault group status.
- `MMVM_L2_*`: L2 VM control/status/protection fault definitions. Visible fields cover L2 cache enable/configuration, invalidation, cache sizing/force-miss controls, dummy page faults, invalidate control, protection fault enable/interrupt policy, fault status/address/default address, identity aperture, transaction limits, and group real-time class bitmap.

Dependencies are implicit: this header supplies numeric constants to AMDGPU register access code elsewhere. The chunk itself depends on no visible local symbols. It is ABI/hardware-contract relevant because the exact masks and shifts define how driver code programs MMHUB registers.

Risks and caveats:

- This is a partial chunk, starting mid-definition and ending mid-line at `MMVM_L2_MM_GROUP_RT_CLASSES__GROUP_28_RT_CLASS_MASK`; do not treat it as a complete header view.
- Several visible fields have shifts but no visible mask nearby, for example some `MIN_MGLS`/`CGLS_DISABLE` fields in DAGB/SDP clock controls, `DAGB1_RD_CNTL_MISC__IO_BYPASS_COMPRESSION__SHIFT`, `DAGB1_RDCLI_ASK2DF_PENDING__NUM__SHIFT`, parts of `DAGB1_SDP_ERR_STATUS`, and some `PCTL_STATUS` fields. Because this is a chunk, missing masks may be generator omissions or may appear outside the provided byte range.
- Repeated client/register patterns make copy/paste or generator errors hard to spot manually; consumers should prefer established helper macros for applying masks/shifts.
- Many constants touch power gating, clock gating, VM invalidation, and protection fault behavior. Incorrect values can cause hangs, stale translations, bad fault reporting, or power-management regressions.

Study notes: read this as generated hardware register metadata, not hand-written driver policy. The useful mental model is: `DAGB1` covers MMHUB data/arbitration/read-client plumbing, `SDP` covers the system data path interface and credits/priorities, `PCTL` covers power/deepsleep/register save machinery, and `MMVM/MMUTCL2` covers VM aperture, L2 cache, invalidation, and fault reporting.

### Chunk 3: `chunk-30d73a404cc3-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB 4.1.0 register field header. It defines preprocessor constants for register bit shifts and masks, not executable logic. The visible portion covers MM VM L2 cache controls, clock-gating controls, performance counters, shared VM aperture registers, VM context controls, invalidation engines, page table address windows, per-context cache fragment sizing, and IOMMU/translation fault controls.

Important symbol patterns:

- `*_SHIFT` constants give bit offsets within 32-bit registers.
- `*_MASK` constants give the corresponding bit masks, generally with `L` suffix.
- Repeated register families are expanded explicitly:
  - `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL`
  - `MMVM_INVALIDATE_ENG0_*` through `MMVM_INVALIDATE_ENG17_*`
  - `MMVM_CONTEXT*_PAGE_TABLE_BASE_ADDR_*`
  - `MMVM_CONTEXT*_PAGE_TABLE_START_ADDR_*`
  - `MMVM_CONTEXT*_PAGE_TABLE_END_ADDR_*`
  - `MMVM_L2_CONTEXT*_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES`

Key configuration areas visible:

- L2 cache and bank selection:
  - `MMVM_L2_BANK_SELECT_RESERVED_CID*`
  - `MMVM_L2_CACHE_PARITY_CNTL`
  - `MMVM_L2_PTE_CACHE_DUMP_CNTL`
  - `MMVM_L2_BANK_SELECT_MASKS`
  - `MMVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES`
- Clock/power behavior:
  - `MMVM_L2_CGTT_CLK_CTRL`
  - `MMVM_L2_CGTT_BUSY_CTRL`
  - `MMUTCL2_VSCH_POWER_STATUS`
- Performance counters:
  - `MMMC_VM_L2_PERFCOUNTER*_CFG`
  - `MMUTCL2_PERFCOUNTER*_CFG`
  - `*_PERFCOUNTER_LO`
  - `*_PERFCOUNTER_HI`
  - `*_PERFCOUNTER_RSLT_CNTL`
- VM apertures and TLB:
  - `MMMC_VM_FB_LOCATION_BASE/TOP`
  - `MMMC_VM_AGP_TOP/BOT/BASE`
  - `MMMC_VM_SYSTEM_APERTURE_LOW_ADDR/HIGH_ADDR`
  - `MMMC_VM_MX_L1_TLB_CNTL`
- VM context setup:
  - `MMVM_CONTEXT*_CNTL`
  - page table base/start/end address register fields
  - `MMVM_CONTEXTS_DISABLE`
- TLB/cache invalidation:
  - `MMVM_INVALIDATE_ENG*_SEM`
  - `MMVM_INVALIDATE_ENG*_REQ`
  - `MMVM_INVALIDATE_ENG*_ACK`
  - `MMVM_INVALIDATE_ENG*_ADDR_RANGE_LO32/HI32`
- IOMMU/translation control:
  - `MMUTCL2_TRANSLATION_BYPASS_BY_VMID`
  - `MMVM_IOMMU_GPU_HOST_TRANSLATION_ENABLE`
  - `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL`
  - `MMVM_IOMMU_CONTROL_REGISTER`
  - `MMUTC_TRANSLATION_FAULT_CNTL0/1`

Dependencies are implicit: this header is meant to be included by AMDGPU driver code that programs MMHUB registers, likely alongside address-definition headers and register access helpers. The constants are ABI/hardware-contract relevant: callers rely on these exact masks and shifts to encode register writes and decode register reads.

Integration role: this file bridges AMD MMHUB hardware documentation/generated register descriptions into C macros usable by the DRM AMDGPU kernel driver. It does not own policy; it supplies low-level field definitions for VM setup, fault handling, cache invalidation, power/clock control, and performance instrumentation.

Risks:

- Any incorrect mask or shift can cause silent hardware misprogramming.
- Repeated generated families make copy/paste or generator errors hard to see manually.
- Many fields are security/stability sensitive, especially VM context permissions, fault-default behavior, IOMMU enablement, and translation bypass VMID masks.
- The chunk starts mid-file and ends at `#endif`, so include guards, license, register address definitions, and earlier field families are not visible here.

Study notes:

- Treat this as hardware ABI data, not normal application code.
- When reading driver code using these macros, pair each `*_MASK` with its matching `*_SHIFT`.
- The invalidation engine blocks are especially relevant for VM/TLB flush behavior.
- The context control blocks expose the major GPU VM fault policy knobs: retry behavior, interrupt enablement, default handling, and read/write/execute/secure fault handling.
- The page table base/start/end register families show that this MMHUB version supports 16 VM contexts and 18 invalidation engines in the visible definitions.
