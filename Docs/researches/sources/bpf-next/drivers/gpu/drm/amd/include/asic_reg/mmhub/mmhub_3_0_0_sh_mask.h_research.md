# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h/chunk-c6771a2ee59d-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h/chunk-c6771a2ee59d-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h/chunk-c6771a2ee59d-00003-of-00004_research.md` |
| 4 | 786432-812646 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h/chunk-c6771a2ee59d-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c6771a2ee59d-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`

**Purpose:** Generated-style AMDGPU register field header for MMHUB 3.0.0, specifically shift and mask constants for MMHUB DAGB/SDP register fields. It contains no executable code, only preprocessor definitions used to compose, extract, or update hardware register bitfields.

**Important symbols/configuration:** The visible chunk defines `_mmhub_3_0_0_SH_MASK_HEADER` include guard and many `#define` pairs following the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

Major visible register groups include:

- `DAGB0_RDCLI0` through `DAGB0_RDCLI23`: read client virtual channel, TLB credit checking, urgency, max/min bandwidth, OSD limiter, and max OSD fields.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI23`: matching write-client controls.
- `DAGB0_RD_CNTL`, `DAGB0_WR_CNTL`: bandwidth windows, round-robin controls, write update behavior.
- `DAGB0_RD_IO_CNTL`, `DAGB0_RD_GMI_CNTL`, `DAGB0_WR_IO_CNTL`, `DAGB0_WR_GMI_CNTL`: priority override and client ID fields.
- `DAGB0_*_CGTT_CLK_CTRL`: clock-gating / light-sleep delay and busy override controls.
- `DAGB0_*_MAX_BURST*` and `DAGB0_*_LAZY_TIMER*`: per-client 4-bit packed controls for clients 0-23.
- `DAGB0_RD_VC*_CNTL`, `DAGB0_WR_VC*_CNTL`: virtual-channel storage credit, bandwidth, and OSD controls.
- Credit/status registers such as `DAGB0_RD_TLB_CREDIT`, `DAGB0_WR_TLB_CREDIT`, `DAGB0_WR_DATA_CREDIT`, FIFO credit controls, pending/busy masks, and full/empty status masks.
- Performance counter controls: `DAGB0_PERFCOUNTER*_CFG`, `DAGB0_PERFCOUNTER_LO/HI`, `DAGB0_PERFCOUNTER_RSLT_CNTL`.
- SDP controls: `DAGB0_SDP_*` priority, VC maps, credits, reserves, error status, request controls, misc controls, arbitration controls, and fatal error status fields.

**Dependencies:** This header has no includes in the visible chunk. It depends only on the C preprocessor and the convention that other AMDGPU register headers/code know the corresponding register addresses and use these mask/shift names.

**Integration role:** Consumers likely include this alongside MMHUB 3.0.0 register offset headers to program AMD GPU MMHUB DAGB/SDP hardware. These constants are ABI/binary-tooling relevant because they encode exact hardware bit layouts; incorrect values would produce wrong MMIO register programming even though the C compiler cannot validate semantic correctness.

**Risks:** The file is highly repetitive and generated-looking, so copy/paste or generator errors are difficult to spot manually. Many masks occupy high bits, use `L`-suffixed constants, and assume 32-bit register semantics; callers must avoid shifting unmasked values or using signed arithmetic accidentally. The provided chunk ends mid-definition at `DAGB0_SDP_CGTT_CLK_CTRL__ON_DELAY_M`, so this is only a partial view and the file’s closing definitions/guard are unavailable here.

**Study notes:** Treat each `*_MASK` as the authoritative field width and each `*_SHIFT` as the insertion/extraction offset. The repeated RD/WR and client-indexed patterns are useful for sanity checking: many client registers share identical layouts, while special registers such as fatal error status and SDP request/error controls carry distinct semantics. For compiler or tooling study, this file is a good example of hardware interface description represented as C macros rather than typed structures.

### Chunk 2: `chunk-c6771a2ee59d-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for MMHUB 3.0.0. It defines `__SHIFT` and `_MASK` constants used by driver code to pack, unpack, and test fields in 32-bit MMHUB hardware registers. The visible chunk starts mid-file, with a truncated leading token (`ASK 0x0000001FL`), so the surrounding register context is not available here.

Important symbol groups:

- `DAGB1_*`: read client, virtual channel, bandwidth, credit, latency, FIFO, performance counter, SDP, and clock-gating controls for DAGB instance 1.
- `DAGB1_RDCLI0` through `DAGB1_RDCLI23`: repeated per-client read-control fields for `VIRT_CHAN`, TLB credit checking, urgency levels, max/min bandwidth, OSD limiter, and max OSD.
- `DAGB1_RD_VC0_CNTL` through `DAGB1_RD_VC5_CNTL`, plus IO/GMI VC controls: per-virtual-channel storage credits, bandwidth throttles, minimum bandwidth, and outstanding-data limits.
- `DAGB1_SDP_*`: SDP enablement, request policy, priorities, VC mapping, tag/credit reserves, error status, arbitration, latency sampling, and clock gating.
- `PCTL_*`: MMHUB power/control block fields for page gating, deep sleep overrides, slice-level deep sleep allowances, RENG RAM execution/index/data access, register-save ranges, status, and perf counters.
- `MMMC_VM_MX_L1_*`: L1 TLB status and performance counter controls.
- `MM_ATC_L2_*`: ATC L2 cache/control/status fields, cache data registers, clock/power controls, SDP port controls, and FFBM access/invalidation fields.
- `MMVM_L2_*`: visible beginning of VM L2 control fields for cache enablement, endian swap modes, fragment processing, invalidation, VMID/cache modes, and queue/cache sizing.

Dependencies are implicit: this header is meant to be included by AMDGPU/MMHUB implementation code alongside address-definition headers. These macros do not perform I/O themselves; they provide constants consumed by register access helpers, bitfield composition macros, or direct read/modify/write logic elsewhere.

Integration role: this file is ABI/binary-tooling-relevant because every mask and shift encodes a hardware register layout. Driver initialization, power management, VM/TLB invalidation, performance counter setup, fault handling, and clock-gating paths can rely on these constants to program MMHUB registers correctly.

Risks:

- Any incorrect mask/shift silently writes the wrong hardware bits, which can cause hangs, bad memory translations, broken power states, incorrect performance data, or missed errors.
- Many repeated blocks differ only by index; copy-generation consistency matters, especially for `DAGB1_RDCLI*`, slice 0/1, and perf counter registers.
- Several fields use full-width masks such as `0xFFFFFFFFL`; consumers must avoid shifting beyond field width or treating these as signed values.
- Reserved fields are exposed as masks but should generally not be modified unless hardware documentation requires it.
- This chunk is partial, so address offsets, include guards, helper macros, and adjacent register definitions are not visible.

Study notes:

- Read macros in pairs: `FIELD__SHIFT` gives bit position; `FIELD_MASK` gives the occupied bits after shifting.
- `DAGB1` appears to describe one DAGB instance’s read/SDP datapath and diagnostics.
- `PCTL` is the power/deep-sleep/register-save control plane.
- `MMMC_VM_MX_L1` covers L1 TLB status/perf.
- `MM_ATC_L2` and `MMVM_L2` cover translation/cache behavior at L2.
- Treat this as generated hardware contract data, not hand-authored logic.

### Chunk 3: `chunk-c6771a2ee59d-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB 3.0.0 register bitfield header. It defines `__SHIFT` and `_MASK` macros for MMHUB/MMVM/MMUTCL2/MMMC register fields, used by C driver code to compose, extract, and update memory-management hardware registers without hard-coded bit positions.

Important symbol groups visible here:

- `MMVM_L2_*`: L2 VM cache control/status/fault registers, including cache sizing, force-miss controls, parity status/control, clock gating, busy status, PTE cache dump controls, bank selection, and credit safety fields.
- `MMVM_L2_PROTECTION_FAULT_*`: fault control/status/address/default-address fields. These expose fault classification such as walker errors, permission faults, mapping errors, client ID, RW/atomic, VMID, VF/VFID, and PRT.
- `MMVM_CONTEXT0_CNTL` through `MMVM_CONTEXT15_CNTL`: repeated per-context VM control fields. Each context has enable, page-table depth/block size, retry behavior, and per-fault interrupt/default enable bits.
- `MMVM_CONTEXTS_DISABLE`: a 16-bit disable bitmap for contexts 0-15.
- `MMVM_INVALIDATE_ENG0..17_*`: repeated invalidation engine semaphore, request, acknowledge, and address-range fields. Requests include per-VMID invalidate bits, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, protection-fault-status clearing, logging, and 4K-only invalidation.
- `MMVM_CONTEXT0..15_PAGE_TABLE_*`: per-context page-table base/start/end address low/high fields. Base address fields shown are full 64-bit split into lo/hi 32, while start/end logical page-number high fields use 4 bits.
- `MMVM_L2_*PER_PFVF_PTE_CACHE_FRAGMENT_SIZES`: shared and per-context fragment-size/bank-select fields for PF/VF PTE cache behavior.
- `MMMC_VM_L2_PERFCOUNTER*` and `MMUTCL2_PERFCOUNTER*`: performance counter configuration/result fields, including event select ranges, mode, enable, clear, triggers, saturation behavior, and counter lo/hi/compare-value fields.
- `MMMC_VM_FB_SIZE_OFFSET_VF0..15`: per-VF framebuffer size/offset packing, with low 16 bits for size and high 16 bits for offset.
- `MMMC_VM_*` shared PF fields: framebuffer offset, system aperture default address, steering, memory power light-sleep timing, cacheable/local sysmem/local FB address windows, aperture control, local FB lock, clock gating, busy control, and no-allocate policy.

Dependencies are purely preprocessor-level. This header does not include code, types, or functions in the visible chunk. It is intended to be consumed by AMDGPU register access helpers elsewhere, usually together with companion offset headers and macros that shift/mask values into MMIO register writes.

Integration role: this file is ABI/binary-tooling relevant because the numeric masks and shifts encode the hardware register layout. Any driver logic that programs MMHUB VM contexts, handles GPU page faults, invalidates TLB/PTE caches, controls SR-IOV PF/VF aperture mappings, or samples MMHUB performance counters depends on these constants matching the ASIC register spec.

Risks:

- The file is highly repetitive; copy/generation errors in one context, invalidation engine, or VF macro could silently program the wrong hardware bit.
- Many fields are split across lo/hi registers. Callers must preserve page-number/address unit assumptions and combine low/high fields correctly.
- Several masks cover multi-bit fields, not booleans, despite similar naming. Callers must shift values before masking or use established field helper macros.
- Fault-control bits can alter interrupt, retry, default-page, and crash behavior; incorrect composition may hide faults or make faults fatal.
- This chunk starts mid-definition and ends truncated at `#define MM`, so file-level guards, includes, license, and following macros are not visible here.

Study notes: treat this as generated register metadata, not hand-authored logic. The most important patterns are the repeated per-context VM controls, repeated invalidate-engine request/ack protocol, fault-status decoding fields, and PF/VF aperture fields. When tracing driver behavior, search for these macro names in MMHUB initialization, VM fault handling, TLB invalidation, SR-IOV setup, and performance counter code.

### Chunk 4: `chunk-c6771a2ee59d-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`

This chunk is the tail of an auto-generated-style AMD MMHUB register mask header for MMHUB 3.0.0. It defines bitfield `__SHIFT` and `__MASK` constants, grouped by `addressBlock` comments, and ends the header with `#endif`. The visible scope covers MMU TCL2 / VM shared / ATC L2 / L2 TLB control, status, translation-assist, and performance-counter registers.

Important symbols and configuration:
- VM aperture/location fields: `MMMC_VM_FB_LOCATION_*`, `MMMC_VM_AGP_*`, `MMMC_VM_SYSTEM_APERTURE_*` define framebuffer, AGP, and system aperture address field masks.
- L1 TLB control: `MMMC_VM_MX_L1_TLB_CNTL__*` exposes enable, system access mode, unmapped access handling, advanced driver model, ECO bits, and `MTYPE`.
- ATC L2 perf counters: `MM_ATC_L2_PERFCOUNTER{0,1}_CFG__*`, `MM_ATC_L2_PERFCOUNTER_{LO,HI}__*`, `MM_ATC_L2_PERFCOUNTER_RSLT_CNTL__*` define event selection, mode, enable/clear, and result routing.
- Translation/fault control: `MMUTCL2_TRANSLATION_BYPASS_BY_VMID__*`, `MMUTC_TRANSLATION_FAULT_CNTL{0,1}__*`, `MMUTCL2_FFBM_ENABLE_CNTL__*` control per-VMID bypass and default fault-page attributes.
- GPUVA VMID assist path: `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_{CNTL,REQUEST_*,RESPONSE_*}__*` defines request payload fields and response bits such as permissions, fragment size, snoop, TMZ, NACK/ACK, and no-allocate hints.
- L2 TLB status/perf: `MML2TLB_TLB0_STATUS__*`, `MML2TLB_TMZ_CNTL__*`, `MMUTCL2_L2TLB_CREDIT_SAFETY_FETCH_RDREQ__*`, and `MML2TLB_PERFCOUNTER{0..3}_CFG__*` plus result/lo/hi registers support TLB diagnostics and profiling.

Dependencies and integration role:
- The file is pure preprocessor data: no functions, structs, or executable logic.
- It is usable only alongside matching register-address definitions and whatever register read/modify/write helpers the driver uses; those are not visible here.
- The grouping strongly suggests direct consumption by AMDGPU MMHUB programming paths for VM setup, fault behavior, translation assist, and perf/debug instrumentation.

Risks:
- The header is repetitive and mask/shift driven, so copy/paste misuse is an obvious risk, especially between similarly named ATC and MML2TLB perf-counter blocks.
- Semantics are hardware-defined; setting bits like `ENABLE_ADVANCED_DRIVER_MODEL`, `TMZ_MODULATION`, fault default attributes, or `TRANSLATION_BYPASS_BY_VMID` incorrectly could alter memory translation/security behavior.
- The chunk starts with a bare `MC_VM_FB_NOALLOC_CNTL__ROUTER_GPA_MODE3_NOALLOC_MASK 0x00000010L` line without visible `#define`; in this partial view that is either truncated context or malformed text, so treat the boundary carefully.

Study notes:
- Read these macros as a register ABI layer: every `__SHIFT` gives bit position, every `__MASK` gives extraction/insertion mask.
- The `addressBlock` comments are the best map for understanding subsystem boundaries in this chunk.
- The most behaviorally meaningful areas here are VM aperture setup, fault default-page policy, VMID translation bypass, and translation-assist request/response encoding; the perf-counter blocks are mostly instrumentation scaffolding.
