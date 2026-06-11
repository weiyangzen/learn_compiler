# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h/chunk-6b143a5b10b9-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h/chunk-6b143a5b10b9-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h/chunk-6b143a5b10b9-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h/chunk-6b143a5b10b9-00004-of-00005_research.md` |
| 5 | 1048576-1063236 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h/chunk-6b143a5b10b9-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6b143a5b10b9-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`

Purpose: this is an AMD GPU MMHUB 9.1 hardware register bitfield header. The visible chunk defines `#define` constants for register field shifts and masks, not executable logic. It is guarded by `_mmhub_9_1_SH_MASK_HEADER` and licensed under the MIT-style AMD notice.

Important symbols/configuration:
- Register block comment: `addressBlock: mmhub_dagbdec`.
- Read client controls: `DAGB0_RDCLI0` through `DAGB0_RDCLI31`, each exposing identical fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, bandwidth enable/value fields, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Write client controls: `DAGB0_WRCLI0` through at least `DAGB0_WRCLI31`, with the same field layout as read clients.
- Global read/write DAGB controls: `DAGB0_RD_CNTL`, `DAGB0_WR_CNTL`, `*_GMI_CNTL`, `*_ADDR_DAGB`, and write-only visible `DAGB0_WR_DATA_DAGB`.
- Virtual-channel controls: `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC7_CNTL`, and `DAGB0_WR_VC0_CNTL` through a truncated `DAGB0_WR_VC7_CNTL`.
- Per-client burst/timer packing registers: `*_MAX_BURST0..3` and `*_LAZY_TIMER0..3` pack eight 4-bit client fields per 32-bit register.
- Clock-gating controls: `DAGB0_RD_CGTT_CLK_CTRL`, `DAGB0_L1TLB_RD_CGTT_CLK_CTRL`, `DAGB0_ATCVM_RD_CGTT_CLK_CTRL`, plus write-side equivalents, with `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and `LS_OVERRIDE*` bits.
- Pending/busy status masks: `DAGB0_RDCLI_ASK_PENDING`, `GO_PENDING`, `GBLSEND_PENDING`, `TLB_PENDING`, `OARB_PENDING`, `OSD_PENDING`, each using full-width `BUSY_MASK 0xFFFFFFFFL`.

Dependencies: visible code has no includes and no type dependencies. It depends only on C preprocessor macro use by other AMDGPU/MMHUB register access code. The paired address/register-name header is not visible here, so this file only supplies field layout, not register offsets.

Integration role: consumers combine these masks/shifts with MMIO read/modify/write helpers to program or decode MMHUB DAGB read/write arbitration, virtual-channel routing, credits, bandwidth throttling, lazy timers, burst limits, TLB credit behavior, clock gating, and busy status.

Risks:
- These constants encode hardware ABI. A wrong shift or mask can silently program the wrong MMIO bits.
- The repetitive generated style makes copy/paste drift hard to spot; many register families intentionally share layouts.
- Masks use `L` suffix; callers should avoid signed-width surprises and use suitable unsigned/register-sized types.
- This chunk is partial: it ends inside `DAGB0_WR_VC7_CNTL__MAX_OSD_MASK`, so the full header may contain additional macros and the final include-guard close.

Study notes:
- Pattern recognition matters: `RDCLI*`/`WRCLI*` are 32 individual clients; `VC*` are eight virtual channels; packed `CLIENT0..31` fields are grouped by 8 per register.
- Most client-control fields are encoded as `FIELD__SHIFT` plus `FIELD_MASK`, with value extraction typically being `(reg & MASK) >> SHIFT`.
- `*_CNTL_MISC` and `*_TLB_CREDIT` are read-side visible in this chunk and define shared credit pools / TLB credit partitioning, useful anchors when tracing MMHUB arbitration setup.

### Chunk 2: `chunk-6b143a5b10b9-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`

Partial chunk of an AMD GPU MMHUB 9.1 register shift/mask header. It contains C preprocessor constants defining bit positions and masks for 32-bit MMHUB hardware registers, used by driver code to compose, extract, or update MMIO register fields safely.

Purpose: provide ABI/hardware-facing register field metadata for MMHUB blocks, especially `DAGB0` and `MMEA0`, with the chunk beginning in the middle of earlier definitions and ending partway through `MMEA1` definitions. Each register field generally appears as paired macros:
`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Important symbols/configuration:
- `DAGB0_*`: controls and status fields for DAGB write/read arbitration, credits, FIFO state, pending client activity, performance counters, and reserved registers.
  - Examples: `DAGB0_WR_CNTL_MISC`, `DAGB0_WR_TLB_CREDIT`, `DAGB0_CNTL_MISC`, `DAGB0_CNTL_MISC2`, `DAGB0_PERFCOUNTER*_CFG`.
- `MMEA0_DRAM_*`: DRAM client-to-group maps, group-to-VC maps, lazy delays, CAM depth/reorder limits, priority aging/queuing/fixed/urgency controls, priority quantization thresholds, and page burst limits.
- `MMEA0_ADDRNORM_*`: address normalization base/limit/offset/hole controls, including interleave channel/socket/die fields and base/limit address fields.
- `MMEA0_ADDRDEC*`: address decode configuration for chip-select ranges, masks, address layout, bank/column/row/rank-machine selection, secondary CS variants, and DRAM hash/harvest controls.
- `MMEA0_IO_*`: IO-side read/write client maps, combine flush timers, group burst limits, priority controls, urgency masks for CIDs 0-31, and quantization thresholds.
- `MMEA0_SDP_*`: SDP arbitration, final burst limits, VC read-only flags, priorities, tag/credit reserves, request controls.
- `MMEA0_EDC_*`, `MMEA0_DSM_*`: error detection/correction counters, modes, status, and error-injection/test controls.
- `MMEA0_CGTT_CLK_CTRL`: clock-gating/timing override fields.
- `MMEA1_DRAM_RD_CLI2GRP_MAP0`: visible start of a repeated MMEA1 register set, truncated mid-mask.

Dependencies: no functions, types, includes, or runtime dependencies are visible in this chunk. Its dependency surface is purely macro-based; consumers must pair these masks/shifts with register address definitions from another header/source.

Integration role: this header is likely included by AMDGPU/MMHUB initialization, tuning, diagnostics, power-management, or debug paths that write hardware registers. The constants are hardware contract data: field widths and locations must match silicon documentation exactly.

Risks:
- Any incorrect shift or mask silently writes the wrong hardware bits, which can corrupt memory routing, arbitration, address decoding, clock gating, or error handling.
- Many fields are duplicated across read/write, DRAM/IO/GMI, CS01/CS23, and MMEA0/MMEA1 patterns; copy/paste drift is a realistic maintenance risk.
- Reserved fields such as `DAGB0_RESERVE0` through `DAGB0_RESERVE101` expose full-width masks but should not be casually written unless the corresponding register semantics are known.
- Error-injection controls like `MMEA0_DSM_CNTL*` and EDC bypass/mode fields are sensitive and should be gated carefully in production code.
- Address normalization/decode masks directly affect physical address mapping and interleaving; misuse can cause severe memory access failures.

Study notes:
- Read macro names structurally: block/register/field, then apply `value << SHIFT` and `MASK` for field packing.
- Watch repeated layout patterns: 2-bit CID group maps, 3-bit group priority coefficients, 4-bit selectors, 8-bit thresholds, and full 32-bit CID urgency masks.
- This chunk is data, not behavior; understanding requires locating callers that use these macros with MMIO read/write helpers and matching address definitions.

### Chunk 3: `chunk-6b143a5b10b9-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB 9.1 register bitfield mask/shift header. It defines preprocessor constants for programming and decoding MMHUB registers, mainly for `MMEA1`, `PCTL`, L1 TLB, and VM L2 SAW blocks. The visible content is declarative: no functions, structs, runtime logic, or includes appear in this chunk.

Important symbol patterns:

- `*_SHIFT` constants give the bit offset for a field.
- `*_MASK` constants give the field mask, usually with `L` suffix.
- Register groups are marked by comments such as `//MMEA1_DRAM_RD_CLI2GRP_MAP1` and address block comments such as `// addressBlock: mmhub_pctldec`.
- Repeated map registers encode multiple packed fields in one 32-bit register, e.g. client IDs `CID0` through `CID31` mapped to 2-bit group fields across `*_CLI2GRP_MAP0/1`.
- Priority/arbitration registers define group-level coefficients, aging, urgency modes, quantum thresholds, burst limits, and virtual-channel mapping for DRAM and IO paths.
- Address normalization/decoder definitions cover base/limit ranges, interleave configuration, hash controls, chip-select base/mask/config/select fields, and DRAM row/column/bank selection.
- Reliability/debug fields include EDC counters and modes, DSM irritator/error-injection controls, parity/status bits, performance counters, and latency sampling.
- Power/control blocks include `PCTL_*` deep sleep, register save ranges, RENG RAM execution, critical register locks, and idle thresholds.
- VM/L1/L2 entries include L1 TLB busy/parity status, L1 perf counter config/result registers, and VM L2 SAW cache/invalidation control fields.

Dependencies and integration role:

- This header is intended to be consumed by AMDGPU driver code together with corresponding register-address headers. Code likely combines these masks/shifts with MMIO read/write helpers, but that usage is not visible here.
- The naming convention embeds hardware block, register, field, and mask/shift semantics, making it ABI-like hardware interface data rather than ordinary application logic.
- It is relevant to binary/tooling work because these constants must match the hardware register layout exactly; generated register headers often form the source of truth for driver MMIO encoding.

Risks and study notes:

- The chunk starts mid-file with a dangling `00L`, so earlier context is missing and the first visible token is incomplete.
- Manual edits are high risk: a one-bit shift or mask error would silently program the wrong hardware field.
- Many registers are duplicated across read/write, DRAM/IO, address decoder instances `0/1`, and PCTL instances `0/1/2`; duplication helps hardware clarity but makes review error-prone.
- Several masks cover high bits such as `0x80000000L`; consumers should use unsigned-width-safe operations where relevant.
- Empty/comment-only register markers such as `//MMEA1_DSM_CNTLB` and `//MMEA1_DSM_CNTL2B` indicate registers or blocks with no visible fields in this slice, not necessarily absence in the full file.
- For study, read this as a hardware register schema: identify the register comment, then pair each field’s `__SHIFT` and `_MASK` to construct or extract the packed value.

### Chunk 4: `chunk-6b143a5b10b9-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`

This chunk is a hardware register bitfield header for AMD MMHUB 9.1. It defines C preprocessor constants for register field shifts and masks, following the `REGISTER__FIELD__SHIFT` / `REGISTER__FIELD_MASK` convention. No executable code is present; consumers use these macros to compose, extract, or update MMIO register values.

Important visible register groups include MMHUB UTCL2/VM L2 blocks: `VM_L2_*`, `ATC_L2_*`, `VM_CONTEXT*`, `VM_INVALIDATE_ENG*`, `MC_VM_L2_PERFCOUNTER*`, SR-IOV VF framebuffer offset registers, MARC relocation registers, IOMMU controls, and PCIe ATS controls. The chunk is organized by generated `// addressBlock:` comments such as `mmhub_utcl2_atcl2dec`, `mmhub_utcl2_vml2pfdec`, `mmhub_utcl2_vml2vcdec`, `mmhub_utcl2_vml2pldec`, `mmhub_utcl2_vml2prdec`, and `mmhub_utcl2_vmsharedhvdec`.

The VM/L2 fields cover cache enablement, fragment processing, endian swap mode, PTE/PDE cache behavior, invalidation controls, context enable/disable, page table base/start/end ranges, protection-fault reporting, dummy-page fault behavior, parity checking, clock gating, and busy/status reporting. `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL` repeat a common layout for per-context VM setup: enable, page-table depth/block size, retry policy, and fault interrupt/default controls. `VM_INVALIDATE_ENG0` through `VM_INVALIDATE_ENG17` expose semaphore, request, acknowledge, and address-range fields for TLB/cache invalidation engines.

The ATC/IOMMU/ATS portions expose address translation cache behavior and PCIe ATS controls. `ATC_L2_CNTL*`, `ATC_L2_CACHE_DATA*`, and `ATC_L2_STATUS*` describe translation request counts, cache invalidate mode, cache entry data, parity/status reporting, and clock/power controls. `VM_PCIE_ATS_CNTL` and `VM_PCIE_ATS_CNTL_VF_0` through `_VF_15` define ATS enable bits, with the PF register also exposing `STU`. The SR-IOV-related `MC_VM_FB_SIZE_OFFSET_VF*` macros split VF framebuffer size and offset into low/high halfwords.

Dependencies are implicit: this header is meant to be paired with register offset/address headers and AMDGPU register access helpers elsewhere. The macros themselves depend only on the C preprocessor. Callers must supply correct read-modify-write logic, usually by masking and shifting values into 32-bit MMIO register words.

Integration-wise, this file is ABI/binary-tooling relevant because the constants encode the hardware software interface for MMHUB 9.1. Driver code that initializes GPU virtual memory, handles VM faults, performs TLB invalidation, enables ATS/IOMMU paths, configures SR-IOV apertures, or programs performance counters relies on these exact bit positions.

Risks are mostly correctness and maintainability risks. These values are hardware-contract data; a wrong mask or shift can silently program the wrong MMIO bit. The repeated per-context and per-engine definitions are easy to misuse by copy/paste. Many address fields are split across `LO32`/`HI32`, with some high fields only 4 or 5 bits wide, so callers must not assume full 64-bit register halves everywhere. This chunk starts and ends mid-file, so include guards, generation metadata, and trailing `UTCL2_CGTT_CLK_CTRL` masks are not visible here.

Study notes: treat this as generated register metadata, not hand-authored logic. When tracing usage, search for the base register names without `__SHIFT`/`_MASK`, especially `VM_L2_CNTL`, `VM_CONTEXT*_CNTL`, `VM_INVALIDATE_ENG*_REQ`, and `VM_L2_PROTECTION_FAULT_STATUS`. The main learning value is understanding how AMDGPU maps VM/MMHUB hardware concepts into named bitfields used by low-level register programming.

### Chunk 5: `chunk-6b143a5b10b9-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`

Partial header chunk defining register bitfield `SHIFT` and `MASK` macros for AMD MMHUB 9.1 hardware blocks. This visible portion is purely preprocessor constants; it contains no functions, structs, runtime logic, or includes.

Purpose: provide symbolic bit positions and masks for MMHUB/UTCL2 memory-controller, VM aperture, TLB, clock-gating, reset, and ATC L2 performance-counter registers. Driver code can use these macros to compose or decode MMIO register values without hard-coded bit arithmetic.

Important visible register groups:

- `UTCL2_CGTT_CLK_CTRL`: clock-gating/test override masks such as `MGLS_OVERRIDE`, `SOFT_STALL_OVERRIDE`, and `SOFT_OVERRIDE`.
- `MC_VM_NB_*`: northbridge/MMIO and DRAM-top configuration, including MMIO base/limit, PCI MMIO enable, VGA hole, top-of-DRAM, TOM2, and framebuffer offset.
- `MC_VM_SYSTEM_APERTURE_*`: default physical page number LSB/MSB and logical low/high aperture address masks.
- `MC_VM_STEERING`: default steering field.
- `MC_SHARED_VIRT_RESET_REQ`: PF/VF reset request bitfields, relevant to virtualization/SR-IOV-style control.
- `MC_MEM_POWER_LS`: memory light-sleep setup/hold timing fields.
- `MC_VM_CACHEABLE_DRAM_ADDRESS_*` and `MC_VM_LOCAL_HBM_ADDRESS_*`: address-range masks for cacheable DRAM and local HBM, plus lock control.
- `MC_VM_FB_LOCATION_*` and `MC_VM_AGP_*`: framebuffer and AGP aperture base/top/bottom fields.
- `MC_VM_MX_L1_TLB_CNTL`: L1 TLB enable, system access mode, unmapped aperture behavior, advanced driver model, memory type, and ATC enable fields.
- `ATC_L2_PERFCOUNTER*`: low/high counter values, compare value, per-counter config, result selection, trigger, enable, clear, and saturate controls.

Dependencies and integration role: this header is meant to be consumed by AMD DRM kernel driver code alongside matching register-address headers. The macros encode ABI-relevant hardware register layout; correctness depends on pairing these masks with the right MMHUB 9.1 register offsets and using kernel MMIO read/write helpers elsewhere.

Risks: wrong mask/shift use can silently program hardware incorrectly, especially for address apertures, VM/TLB policy, PF/VF reset signaling, and performance-counter control. Several fields span high bits or full 32-bit registers, so callers must preserve unrelated bits when updating individual fields. Address fields are masked forms, not necessarily byte addresses; users must understand the register’s address granularity before shifting physical/logical addresses into these fields.

Study notes: this file is generated-style hardware definition data. Read it as a map from register names to bitfield layout. Useful patterns are `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; driver code likely combines them with helper macros to set/clear fields. The visible chunk ends with `#endif`, indicating this is the tail of the header.
