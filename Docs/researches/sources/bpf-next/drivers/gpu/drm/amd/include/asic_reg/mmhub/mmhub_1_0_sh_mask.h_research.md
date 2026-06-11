# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h/chunk-ef83860b704b-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h/chunk-ef83860b704b-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h/chunk-ef83860b704b-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h/chunk-ef83860b704b-00004-of-00005_research.md` |
| 5 | 1048576-1119149 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h/chunk-ef83860b704b-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ef83860b704b-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`

**Purpose:**  
This is an AMDGPU hardware register bitfield mask/shift header for MMHUB 1.0, specifically the `mmhub_dagbdec` address block. It provides C preprocessor constants for encoding and decoding fields inside 32-bit MMHUB DAGB registers. The chunk is entirely macro definitions; there are no functions, structs, or runtime logic.

**Important symbols/configuration:**  
The visible macros follow a strict naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major visible register families include:

- `DAGB0_RDCLI0` through `DAGB0_RDCLI15`: read client configuration fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, urgency thresholds, bandwidth limits, and OSD limits.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI15`: equivalent write client configuration fields.
- `DAGB0_RD_CNTL` / `DAGB0_WR_CNTL`: control fields for SCLK frequency, bandwidth windows, IO level override, and shared VC count.
- `DAGB0_*_GMI_CNTL`: EA credit, level, max burst, lazy timer.
- `DAGB0_*_ADDR_DAGB`, `DAGB0_WR_DATA_DAGB`: DAGB enable, jump-ahead, self-init disable, and `WHOAMI`.
- `DAGB0_*_MAX_BURST*` and `*_LAZY_TIMER*`: per-VC or per-client 4-bit fields packed across 32-bit registers.
- `DAGB0_*_VC0_CNTL` through `VC7_CNTL`: virtual-channel credit and bandwidth controls.
- Pending/status registers such as `DAGB0_RDCLI_ASK_PENDING`, `GO_PENDING`, `TLB_PENDING`, etc., using full-width `BUSY_MASK`.
- Diagnostic/performance macros: `DAGB0_FIFO_EMPTY`, `FIFO_FULL`, `PERFCOUNTER_LO`, `PERFCOUNTER_HI`, `PERFCOUNTER0_CFG` through `2_CFG`, and `PERFCOUNTER_RSLT_CNTL`.
- Reserved registers `DAGB0_RESERVE0` through `DAGB0_RESERVE17`.
- Start of repeated `DAGB1_*` definitions, mirroring `DAGB0_*`; the chunk ends partway through `DAGB1_RD_CNTL_MISC__EA_POOL_CREDIT_MASK`.

**Dependencies:**  
This header has only an include guard and macro constants. It depends on consumers including it alongside address-definition headers that define the actual register offsets. The visible file itself does not include other headers.

**Integration role:**  
Driver code can use these masks and shifts to construct MMIO register values, extract fields from register reads, and configure MMHUB DAGB read/write scheduling, credits, clock gating, performance counters, and client/VC routing. It is ABI/binary-tooling relevant because these constants encode hardware-visible register layout; incorrect values directly alter MMIO programming.

**Risks:**  
The definitions are repetitive and likely generated, so hand edits are high risk. A single wrong mask or shift can corrupt unrelated fields in the same 32-bit register. Many fields share layouts across read/write, client, VC, and DAGB instances; copy/paste drift would be hard to detect by compilation alone. The chunk is incomplete, so later `DAGB1` and subsequent blocks may contain additional fields or closing guards not visible here.

**Study notes:**  
Read these macros as register-layout metadata, not executable logic. For each field, the mask indicates occupied bits and the shift indicates where an unshifted field value should be placed. Common layouts recur: client registers use fields for virtual channel, TLB credit checking, urgency, max/min bandwidth, and OSD limiting; packed client/VC tables usually allocate 4 bits per entry. Use adjacent address headers and the consuming AMDGPU code to understand when these fields are programmed.

### Chunk 2: `chunk-ef83860b704b-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h` (chunk 2/5)

This chunk is a register bitfield definition header for AMD MMHUB hardware. It does not implement logic; it exposes `__SHIFT` and `__MASK` macros used by driver code to pack/unpack MMIO register fields for MMHUB sub-blocks, especially `DAGB1` and `MMEA0`.

**Purpose**
- Encodes hardware register layouts for arbitration, bandwidth, credit, urgency, perf-counter, and address-decoding controls.
- Provides the ABI-level contract between C driver code and ASIC registers: field names, bit positions, and masks.

**Important symbols/configuration visible here**
- `DAGB1_*`: dense set of read/write-path controls for a DAGB instance.
  - Per-client write controls: `DAGB1_WRCLI0` through `DAGB1_WRCLI15` with fields like `VIRT_CHAN`, `URG_HIGH/LOW`, `MAX_BW`, `MIN_BW`, `OSD_LIMITER_ENABLE`, `MAX_OSD`.
  - Per-VC controls: `DAGB1_WR_VC0_CNTL` through `DAGB1_WR_VC7_CNTL` with storage/EA credits and BW/OSD limits.
  - Shared/global controls: `DAGB1_WR_CNTL`, `DAGB1_WR_CNTL_MISC`, `DAGB1_WR_TLB_CREDIT`, `DAGB1_WR_DATA_CREDIT`, `DAGB1_WR_MISC_CREDIT`, `DAGB1_CNTL_MISC`, `DAGB1_CNTL_MISC2`.
  - Status/pending registers: `*_ASK_PENDING`, `*_GO_PENDING`, `*_GBLSEND_PENDING`, `*_TLB_PENDING`, `*_OARB_PENDING`, `*_OSD_PENDING`.
  - Perf instrumentation: `DAGB1_PERFCOUNTER_LO/HI`, `DAGB1_PERFCOUNTER[0-2]_CFG`, `DAGB1_PERFCOUNTER_RSLT_CNTL`.
- `MMEA0_*`: DRAM/IO client grouping, priority, and address decode programming.
  - Client-to-group routing: `MMEA0_DRAM_RD/WR_CLI2GRP_MAP[0-1]`, `MMEA0_IO_RD/WR_CLI2GRP_MAP[0-1]`.
  - Group-to-VC mapping: `MMEA0_DRAM_RD/WR_GRP2VC_MAP`.
  - Scheduling knobs: `*_LAZY`, `*_CAM_CNTL`, `*_PAGE_BURST`, `*_PRI_AGE`, `*_PRI_QUEUING`, `*_PRI_FIXED`, `*_PRI_URGENCY`, `*_PRI_QUANT_PRI[1-3]`.
  - Address normalization/decoding: `MMEA0_ADDRNORM_*`, `MMEA0_ADDRDEC_*`, `MMEA0_ADDRDECDRAM_ADDR_HASH_*`, `MMEA0_ADDRDEC[0-1]_*`.
  - IO urgency masking: `MMEA0_IO_RD/WR_PRI_URGENCY_MASK` exposes per-CID enable bits.

**Dependencies**
- This header depends on consumers that actually read/write registers; it only defines field metadata.
- It also implicitly depends on companion register-address definitions not visible in this chunk, since masks/shifts alone are insufficient to access hardware.
- Kernel/driver code using it will need standard bitfield composition patterns such as `(value << SHIFT) & MASK`.

**Integration role**
- Sits at the lowest hardware-facing layer of the AMDGPU MMHUB stack.
- Likely used when programming request arbitration, QoS, TLB/data credits, burst sizing, address hashing, chip-select layout, and performance counters during init, resume, tuning, or debug flows.

**Risks**
- Extremely repetitive macro families (`WRCLI0..15`, `VC0..7`, `CID0..31`, `ADDRDEC0/1`) make copy/paste or generation errors hard to spot.
- Misprogramming any `SHIFT/MASK` pair would silently corrupt register fields and could cause hangs, bad routing, or performance pathologies.
- Many fields are resource/credit/priority controls; invalid values may not fail obviously and instead degrade fairness or deadlock behavior.
- `RESERVE*` macros and full-width `BUSY_MASK` fields show that some registers are opaque/status-only; accidental writes would be risky.
- The chunk ends mid-definition (`#define MM...`), so this is only a partial view of the file.

**Study notes**
- Read the chunk in blocks rather than linearly:
  1. `DAGB1` credit/arbitration/perf-counter programming.
  2. `MMEA0` DRAM grouping and priority policy.
  3. `MMEA0` IO grouping and urgency masks.
  4. `MMEA0` address normalization and DRAM address decode/hash selection.
- Repeated naming patterns are meaningful:
  - `__SHIFT` = bit start, `__MASK` = field mask.
  - `RD` vs `WR`, `DRAM` vs `IO`, `CLI2GRP` vs `GRP2VC`, `CS` vs `SECCS`, `ADDRDEC0` vs `ADDRDEC1`.
- For later code tracing, search for a small anchor set first: `DAGB1_WR_CNTL_MISC`, `MMEA0_DRAM_RD_CLI2GRP_MAP0`, `MMEA0_ADDRNORM_BASE_ADDR0`, `MMEA0_IO_RD_PRI_URGENCY_MASK`.

### Chunk 3: `chunk-ef83860b704b-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB 1.0 register bitfield mask header. It defines `#define` constants for register field shifts and masks, mainly for `MMEA0_*` and `MMEA1_*` memory/MMIO hub blocks. The visible code contains no functions or types; its purpose is to let driver code compose, extract, and update hardware register fields safely by symbolic names instead of hard-coded bit constants.

Important symbol groups include arbitration and QoS fields such as `*_CLI2GRP_MAP*`, `*_GRP2VC_MAP`, `*_PRI_AGE`, `*_PRI_QUEUING`, `*_PRI_FIXED`, `*_PRI_URGENCY`, `*_PRI_QUANT_PRI*`, and `*_URGENCY_MASK`. These map client IDs to groups, groups to virtual channels, and define aging/queueing/fixed/urgency coefficients and thresholds for DRAM and IO read/write paths. `*_SDP_*` symbols configure SDP arbitration, burst limits, priority, credits, tag/VC reserves, request controls, and latency sampling. `*_PERFCOUNTER*` symbols define performance counter selection, modes, enable/clear bits, result controls, and 48-bit counter split fields. `*_EDC_*` and `*_DSM_*` symbols expose error detection/correction counters and diagnostic/error-injection controls. `MMEA1_ADDRNORM_*`, `MMEA1_ADDRDEC*`, and `MMEA1_ADDRDECDRAM_*` fields cover address normalization, DRAM hole handling, interleave/fabric destination configuration, bank/channel/rank/chip-select selection, hash/XOR controls, and chip-select base/mask/config layouts.

Dependencies are implicit C preprocessor consumers in the AMD DRM driver tree. This header likely pairs with a register-offset header and common register access helpers that use `FIELD_PREP`, manual shifts, or AMD-style macros. The constants use unsigned-looking hex values with `L` suffixes and 32-bit masks, including high-bit masks like `0x80000000L`, so consumers must treat them consistently with the expected register-width type.

Integration role is ABI/binary-tooling relevant because these constants encode the hardware register layout. Any mismatch changes MMIO programming behavior, performance counter interpretation, error handling, address decoding, or memory arbitration. The repeated `MMEA0`/`MMEA1` patterns suggest parallel hardware instances with nearly identical bit layouts.

Risks: the chunk begins mid-token with `EA0_IO_WR_PRI_URGENCY_MASK__CID23_MASK_MASK`, indicating this is a partial view and the preceding `#define MM...` is unavailable here. There are empty/comment-only register markers such as `//MMEA0_DSM_CNTLB`, `//MMEA0_DSM_CNTL2B`, and `//MMEA1_DSM_CNTL2B`, which may be intentional reserved/undocumented registers or generated omissions. Because masks and shifts are hand-consumed constants, off-by-one shifts, signed promotion of `L` high-bit masks, or using a field value without masking can silently corrupt adjacent register fields.

Study notes: read these names by hierarchy: instance (`MMEA0`/`MMEA1`), functional block (`DRAM`, `IO`, `SDP`, `ADDRDEC`, `EDC`, `DSM`), register, then field. Many repeated layouts use 2-bit client group fields, 3-bit coefficients/VC selections, 4-bit priorities/selectors, 6-bit credit fields, 8-bit thresholds, and full 32-bit CID masks. Treat this file as hardware contract data, not algorithmic code.

### Chunk 4: `chunk-ef83860b704b-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`

This chunk is a generated-style C header defining bit shifts and masks for AMD MMHUB 1.0 hardware registers. It contains no functions or types; its purpose is to provide symbolic constants for register field extraction/composition in the AMD DRM GPU driver.

Important symbols are grouped by hardware address blocks and register names. The visible sections cover `mmhub_pctldec`, `mmhub_l1tlb_vml1dec`, `mmhub_l1tlb_vml1pldec`, `mmhub_l1tlb_vml1prdec`, `mmhub_utcl2_atcl2dec`, `mmhub_utcl2_vml2pfdec`, and `mmhub_utcl2_vml2vcdec`. Each field generally has paired macros like `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, for example `VM_L2_CNTL__ENABLE_L2_CACHE__SHIFT` plus `VM_L2_CNTL__ENABLE_L2_CACHE_MASK`.

Major configuration areas visible here include MMHUB power/deep-sleep controls (`PCTL_MISC`, `PCTL_MMHUB_DEEPSLEEP`, `PCTL_PG_*`), register-save engine controls (`PCTL{0,1,2}_RENG_*`, `PCTL*_STCTRL_REGISTER_SAVE_*`), L1 TLB status/performance counters (`MC_VM_MX_L1_*`), ATC L2 translation/cache controls (`ATC_L2_*`), VM L2 cache/protection fault controls (`VM_L2_*`), VM context controls for contexts 0 through 15, and VM invalidate engines 0 through 17 with semaphore/request/ack/address-range fields.

Dependencies are implicit: users of this header need matching register address definitions from adjacent AMD asic register headers, plus common AMDGPU register helper macros that write masked fields. This file itself only supplies numeric constants, so correctness depends on consumers pairing these masks with the correct MMIO register offsets.

Integration role is ABI/hardware-facing rather than application-facing. These macros encode the contract between the driver and the GPU’s MMHUB register layout. They are likely used by VM setup, TLB invalidation, GPU fault handling, clock/power gating, and performance counter code.

Risks are mostly hardware-programming risks. Incorrect masks or shifts can silently corrupt unrelated register fields. Many repeated families, such as `VM_CONTEXT{0..15}_CNTL`, `VM_INVALIDATE_ENG{0..17}_REQ`, and `_ACK`, are mechanically similar, so copy/paste or generation drift is easy to miss. Several masks span high bits such as `0x80000000L`; users should preserve unsigned-width expectations when combining values. The provided chunk starts and ends mid-file, so include guards, license text, earlier register families, and trailing definitions are not visible.

Study notes: read these macros as register-field metadata, not behavior. The naming convention is `REGISTER__FIELD__SHIFT` for bit position and `REGISTER__FIELD_MASK` for field width/location. The repeated invalidate-engine macros show the driver can target per-VMID invalidation, select flush type, invalidate L2 PTE/PDE and L1 PTE caches, clear fault status, then observe acknowledgements. The VM context controls define enable/depth/block-size and per-fault interrupt/default behavior, which are central to GPU virtual memory setup.

### Chunk 5: `chunk-ef83860b704b-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB 1.0 register bitfield header. It defines `#define` constants for register field shifts and masks, used by driver code to compose, extract, and update MMHUB/UTCL2/IOMMU/ATS/performance-counter register values.

Important visible symbol groups:

- `VM_CONTEXT3_PAGE_TABLE_END_ADDR_*` through `VM_CONTEXT15_PAGE_TABLE_END_ADDR_*`: low/high logical page number masks for VM context page-table end addresses. Low fields are full 32-bit, high fields expose 4 bits.
- `MC_VM_L2_PERFCOUNTER*_CFG`, `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`, `MC_VM_L2_PERFCOUNTER_LO/HI`: UTCL2 VM L2 performance counter selection, enable, clear, trigger, result, compare, and counter fields.
- `MC_VM_FB_SIZE_OFFSET_VF0` through `VF15`: per-virtual-function framebuffer size/offset fields, split into 16-bit size and 16-bit offset.
- `VM_IOMMU_*`, `VM_PCIE_ATS_CNTL*`: IOMMU enable/performance optimization and PCIe ATS/ATC enable controls, including per-VF `ATC_ENABLE`.
- `MC_VM_MARC_*`: MARC base, relocation, length, enable, and readonly fields for four regions; low parts are page-aligned at bit 12 and high parts use 20-bit masks.
- `MC_VM_NB_*`, `MC_VM_FB_OFFSET`, aperture/default address registers, HBM/cacheable DRAM address ranges, reset request, and memory power fields: platform/framebuffer/aperture-related MMHUB configuration.
- `MC_VM_MX_L1_TLB_CNTL`: L1 TLB enable, system access mode, unmapped access, advanced driver model, memory type, and ATC enable fields.
- `ATC_L2_PERFCOUNTER*`: ATC L2 performance counter result/control definitions.
- `MMEA{0,1}_EDC_CNT*_VG20`: VG20-specific EDC count fields for SEC/DED/SED error counters across DRAM, GMI, IO, RRET/WRET tag memories, page memories, and MAM memories.
- `MC_VM_XGMI_LFB_CNTL` and `MC_VM_XGMI_LFB_SIZE`: PF LFB region/count and size fields for XGMI local framebuffer controls.
- Ends with `#endif`, so this is the tail of a guarded header.

Dependencies and integration role: this file has no functions or includes in the visible chunk; it supplies preprocessor constants consumed by AMDGPU register programming code, typically alongside register offset headers and helper macros that apply `*_MASK` and `*_SHIFT` values. The `addressBlock` comments organize definitions by hardware decode block, which helps map fields back to MMHUB submodules.

Risks:

- The chunk begins mid-token (`2__LOGICAL_PAGE_NUMBER_LO32__SHIFT`), so the first visible line is incomplete in isolation.
- These constants are hardware ABI-like definitions; incorrect masks/shifts can silently program wrong MMIO bits.
- Many repeated per-context/per-VF/per-counter definitions differ only by index, so copy/paste or generated-source drift is a realistic maintenance risk.
- Several masks use `L`-suffixed constants such as `0x80000000L`; consumers should use suitable unsigned-width handling to avoid sign/width surprises on unusual compilation targets.
- VG20-specific EDC symbols are interleaved into the generic MMHUB mask header; callers must select chip-specific fields carefully.

Study notes: read this as register metadata, not executable logic. For each field, the name pattern is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. To construct a register value, shift the field value by `SHIFT` and mask with `MASK`; to decode, mask then shift down. The comments identify the hardware block boundaries and are the best starting points for understanding which driver subsystem is likely to use each cluster.
