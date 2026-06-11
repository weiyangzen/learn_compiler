# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h/chunk-38a1b3bfa65c-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h/chunk-38a1b3bfa65c-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h/chunk-38a1b3bfa65c-00003-of-00004_research.md` |
| 4 | 786432-810759 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h/chunk-38a1b3bfa65c-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-38a1b3bfa65c-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for MMHUB 2.0.0. It defines `#define` constants for register field shifts and masks, not executable logic. The visible portion is guarded by `_mmhub_2_0_0_SH_MASK_HEADER` and is organized by MMHUB address blocks, mainly `mmhub_dagbdec` and the start of `mmhub_mmea_mmeadec`.

Important symbol patterns:

- `REGISTER__FIELD__SHIFT`: bit offset for a register field.
- `REGISTER__FIELD_MASK`: bit mask for the same field.
- `DAGB0_RDCLI0` through `DAGB0_RDCLI18`: read-client configuration fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, urgency thresholds, max/min bandwidth controls, OSD limiter, and max outstanding requests.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI18`: analogous write-client configuration.
- `DAGB0_RD_CNTL` / `DAGB0_WR_CNTL`: shared read/write control fields for clock frequency, bandwidth windows, IO level override, and shared VC count.
- `DAGB0_*_GMI_CNTL`, `*_ADDR_DAGB`, `*_OUTPUT_DAGB_*`, `*_VCn_CNTL`, `*_CNTL_MISC`, and `*_TLB_CREDIT`: tuning surfaces for credits, virtual channels, bursts, timers, DAGB enablement, TLB credits, and client/VC routing.
- `DAGB0_*_CGTT_CLK_CTRL`: clock-gating/light-sleep override controls, with repeated fields like `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and `LS_OVERRIDE_*`.
- Pending/status registers such as `DAGB0_RDCLI_ASK_PENDING`, `DAGB0_WRCLI_GO_PENDING`, and related `*_BUSY_MASK` values expose full-width busy bitmaps.
- Performance counter fields include `DAGB0_PERFCOUNTER_LO`, `DAGB0_PERFCOUNTER_HI`, `DAGB0_PERFCOUNTER{0,1,2}_CFG`, and `DAGB0_PERFCOUNTER_RSLT_CNTL`.
- `DAGB0_RESERVE0` through `DAGB0_RESERVE131` are full-width reserved register masks.
- `MMEA0_DRAM_*_CLI2GRP_MAP*`, `MMEA0_DRAM_*_GRP2VC_MAP`, and `MMEA0_DRAM_*_LAZY` begin DRAM client-to-group, group-to-VC, and lazy timing mappings.

Dependencies are implicit C preprocessor use only. This header depends on consumers including it alongside the corresponding register address header, because this file provides field positions and masks but not register offsets. It has no functions, structs, includes, or runtime dependencies in the visible chunk.

Integration role: AMDGPU MMHUB code can use these constants to compose MMIO register values safely, typically by clearing a `_MASK` and inserting a shifted field value using the matching `_SHIFT`. The constants form part of the hardware ABI between the driver and AMD ASIC register layout, so bit accuracy is critical.

Risks:

- The file is highly repetitive; copy-generation or manual-edit errors in a single mask/shift pair could silently program the wrong hardware bits.
- Many fields are full-width `0xFFFFFFFFL`; consumers must avoid treating those as narrow booleans.
- The `L` suffix means constants are `long`; width assumptions can vary by C environment, though kernel builds usually handle these patterns consistently.
- The visible chunk ends mid-definition at `MMEA0_DRAM_WR_LAZY__GROUP1_DELAY__SHIFT`, so this is not a complete view of the file and should not be used to validate full header integrity.

Study notes: read the names hierarchically: block/register/field. `RD` and `WR` variants mirror each other heavily. `CLI` refers to clients, `VC` to virtual channels, `CID` to client IDs, `DAGB` to the arbitration/dispatch block in this MMHUB area, and `CGTT_CLK_CTRL` to clock-gating controls. For actual programming semantics, this header must be paired with address definitions and the driver code that writes these registers.

### Chunk 2: `chunk-38a1b3bfa65c-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB 2.0.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible slice starts mid-register and ends mid-`MM_ATC_L2_CNTL2`, so it is only a partial view of the file.

Important visible symbol groups:

- `MMEA0_DRAM_*`: DRAM arbitration and scheduling fields, including CAM depths, reorder limits, burst limits, priority aging/queuing/fixed/urgency coefficients, quantized priority thresholds, and read/write grouping.
- `MMEA0_ADDRNORM_*` and `MMEA0_ADDRDEC*`: address normalization and DRAM/GMI decode fields, including base/limit ranges, interleave configuration, DRAM holes, bank/channel/rank masks, address hash XOR controls, harvesting ranges, chip-select base/mask/config, column/row/bank selectors, and row-mapping selectors.
- `MMEA0_IO_*`: IO read/write client-to-group maps for CIDs 0-31, combine-flush timers, burst limits, priority coefficients, urgency controls, urgency masks, and quantized priority thresholds.
- `MMEA0_SDP_*`: SDP arbitration, final burst limits, read-only VC flags, error/halt behavior, DRAM/IO priority, tag/response credits, VC reserves, request control, and related misc policy bits.
- `MMEA0_PERFCOUNTER*`, `PCTL_PERFCOUNTER*`, `MMMC_VM_MX_L1_PERFCOUNTER*`: performance counter config/result fields with common `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, `CLEAR`, trigger, and saturation controls.
- `MMEA0_EDC_*`, `MMEA0_DSM_*`: error detection/correction counters, EDC mode/status, DSM single-write and error-injection controls for DRAM/GMI/IO command/data/page/tag memories.
- `MMEA0_CGTT_CLK_CTRL`: clock-gating timing and soft override/stall fields.
- `PCTL_*`: power/deep-sleep and register-engine control fields, including deep-sleep masks for DS0-DS16, power-gating ignore flags, RENG RAM index/data/execute controls, state-controller register-save ranges/exclusions, and PCTL tile idle/critical-register lock flags.
- `MMMC_VM_MX_L1_TLB*_STATUS`: L1 TLB busy and parity-error status bits for TLB0-TLB7.
- `MM_ATC_L2_CNTL`: ATC L2 translation/cache control fields; `MM_ATC_L2_CNTL2` begins but is truncated in the prompt.

Dependencies are implicit: this header provides bit positions and masks only. It does not define register addresses, accessors, types, or helper macros in the visible chunk. Consumers must combine these masks/shifts with register address definitions and MMIO read/modify/write helpers elsewhere.

Integration role: this file is ABI/binary-tooling-relevant because these constants encode hardware register layout. Driver code can use them to construct exact 32-bit MMIO values for MMHUB arbitration, address decoding, power control, TLB status, performance counters, and error-injection paths.

Risks and cautions:

- The chunk is partial; the opening define is missing its register/comment context, and `MM_ATC_L2_CNTL2` is cut off.
- Mask/shift values are hardware-contract constants. A one-bit typo can silently program the wrong hardware field.
- Many fields repeat across read/write, DRAM/IO/GMI, PCTL0/1/2, and ADDRDEC0/1. Copy-paste or generator mistakes would be hard to spot without comparing against the hardware spec.
- High-bit masks such as `0x80000000L` should be handled with unsigned-aware register code to avoid sign-extension surprises in downstream expressions.

Study notes: read this as a register schema, not executable logic. The most useful navigation strategy is by prefix: `MMEA0_*` for memory-engine arbitration/addressing/error controls, `PCTL*` for power/control state machinery, `MMMC_VM_MX_L1_*` for L1 TLB status/perf, and `MM_ATC_L2_*` for translation-cache controls.

### Chunk 3: `chunk-38a1b3bfa65c-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`

This chunk is a generated AMDGPU register bitfield header for MMHUB 2.0.0. It defines `#define` constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible portion covers MMHUB address-translation/cache control, virtual-memory L2 control, VM context setup, invalidation engines, performance counters, SR-IOV VF framebuffer partitioning, MARC relocation windows, and IOMMU/PCIe ATS controls.

Important symbol groups:
- `MM_ATC_L2_*`: ATC L2 cache data/control/status fields, including cache validity, VMID mode, invalidation delay, parity status, clock gating, memory light-sleep, and SDP port clock enables.
- `MMVM_L2_*`: MM VM L2 cache control/status/fault handling. Key fields include cache enable, fragment processing, endian swap modes, PDE/PTE cache behavior, invalidate controls, parity controls, identity aperture ranges, protection fault status/address/default address, and clock-gating controls.
- `MMVM_CONTEXT{0..15}_CNTL`: repeated per-context VM control fields for enabling contexts, page-table depth/block size, retry behavior, and interrupt/default handling for range, dummy-page, PDE0, valid, read, write, and execute protection faults.
- `MMVM_CONTEXTS_DISABLE`: bitmask fields for disabling VM contexts 0 through 15.
- `MMVM_INVALIDATE_ENG{0..17}_{SEM,REQ,ACK,ADDR_RANGE_*}`: repeated invalidation engine semaphore, request, acknowledgement, and address-range fields. Requests include per-VMID invalidation, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, fault-status clearing, logging, and 4K-only invalidation.
- `MMMC_VM_L2_PERFCOUNTER{0..7}_CFG`, `MMMC_VM_L2_PERFCOUNTER_RSLT_CNTL`, `MMMC_VM_L2_PERFCOUNTER_{LO,HI}`: performance counter selection, mode, enable/clear, result control, and counter/compare fields.
- `MMMC_VM_FB_SIZE_OFFSET_VF{0..31}`: repeated SR-IOV virtual-function framebuffer size and offset fields.
- `MMMC_VM_MARC_*`: MARC base, relocation, length, enable, and readonly fields for four regions.
- `MMVM_IOMMU_*` and `MMVM_PCIE_ATS_*`: IOMMU enable/performance optimization and PCIe ATS/STU/ATC enable fields. The chunk ends mid-definition at `MMVM_PCIE_ATS_C`, so later ATS VF definitions are not visible.

Dependencies are purely preprocessor-level: this header does not include code, types, functions, or other headers in the visible chunk. It is intended to be consumed by AMDGPU driver C code that performs MMIO register read-modify-write operations using these masks and shifts alongside companion register address headers.

Integration role: these constants are the ABI-like contract between driver code and GPU hardware registers. They let higher-level MMHUB/VM code configure GPU virtual memory, issue TLB/cache invalidations, decode fault status, manage SR-IOV VF address windows, and control ATS/IOMMU behavior without embedding numeric bit positions at call sites.

Risks:
- Incorrect masks or shifts can silently program hardware incorrectly; many fields control VM fault behavior, invalidation, cache state, and SR-IOV isolation.
- Repeated per-context and per-engine definitions are highly mechanical, making copy/paste or generator errors hard to notice by inspection.
- Some masks use high bits such as `0x80000000L`; consumers should use unsigned-width-safe operations where needed.
- The chunk is partial: it starts after a truncated macro name and ends inside another macro group, so header guards, includes, licensing, full register coverage, and any generator metadata are unavailable here.

Study notes: read these definitions as register-field metadata, not executable logic. The main structure is by hardware `addressBlock` comments, then by register, then by fields. For any use site, pair a field’s `_MASK` with its `_SHIFT`; do not assume contiguous field width without checking the mask. Repetition across contexts, invalidation engines, VFs, and MARC windows suggests driver code may index companion register-address tables while using these identical field layouts.

### Chunk 4: `chunk-38a1b3bfa65c-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`

This chunk is the tail of an AMDGPU MMHUB 2.0 register field shift/mask header. It defines preprocessor constants for bit positions and masks used when programming or decoding MMHUB/MMVM/MMUTCL2 registers. There are no functions, types, or runtime logic here; its role is ABI-adjacent hardware register description for driver code.

Important symbols/configuration visible:

- `MMVM_PCIE_ATS_CNTL_VF_2` through `MMVM_PCIE_ATS_CNTL_VF_31` expose `ATC_ENABLE` at bit 31 with mask `0x80000000L`, likely per virtual function register fields.
- `MMUTCL2_CGTT_CLK_CTRL` defines clock-gating timing/override fields:
  - `ON_DELAY`, `OFF_HYSTERESIS`
  - `SOFT_OVERRIDE_EXTRA`, `MGLS_OVERRIDE`
  - `SOFT_STALL_OVERRIDE`, `SOFT_OVERRIDE`
- `MMMC_SHARED_ACTIVE_FCN_ID` identifies active function state with `VFID` bits 0-4 and `VF` at bit 31.
- Shared PF decode block fields cover MMIO aperture, PCI control/arbitration, top-of-DRAM, FB offset, system aperture default address, steering, reset requests, memory power timings, cacheable/local HBM ranges, and APT control.
- Shared VC decode block fields cover framebuffer/AGP location registers, system aperture low/high logical addresses, and `MMMC_VM_MX_L1_TLB_CNTL` L1 TLB behavior.
- ATC L2 performance counter fields include low/high counter values, compare value, counter configuration, trigger control, clear/enable bits, and saturation behavior.

Dependencies are purely textual C preprocessor use. Consumers are expected to combine these constants with register addresses from companion headers and with standard AMDGPU register access helpers. This file depends on the broader convention that `__SHIFT` values define field offsets and `__MASK` values define already-shifted bitmasks.

Integration role: this header lets MMHUB driver code manipulate hardware registers without hard-coded numeric bit positions. It is especially relevant to GPU virtual memory setup, PCI ATS/ATC behavior, SR-IOV VF/PF state, framebuffer/system aperture configuration, L1 TLB control, clock-gating control, and performance counter programming.

Risks and gotchas:

- The chunk begins mid-definition: `NTL_VF_1__ATC_ENABLE_MASK` is visible without its full register prefix or matching shift in this prompt.
- Mask constants use `L` suffix; callers should be careful with signedness and width when composing 32-bit register values.
- Many fields are full-width or high-bit masks, so accidental use without masking/shift helpers can corrupt unrelated register bits.
- Repeated VF definitions are mechanically similar; copy-paste or generator errors would be hard to spot manually.
- This file ends with `#endif`, so it is the closing portion of a guarded header, but the guard name is not visible in the chunk.

Study notes: treat this as generated hardware metadata, not business logic. The useful way to read it is by address block: PCI ATS per-VF enable, MMUTCL2 clock gating, shared PF/VC virtual memory aperture setup, then ATC L2 perf counters. To understand behavior, follow downstream usages of these macros in AMDGPU MMHUB/MMVM initialization and register programming code.
