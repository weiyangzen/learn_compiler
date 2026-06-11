# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Chunk count: 18

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00001-of-00018_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00002-of-00018_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00003-of-00018_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00004-of-00018_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00005-of-00018_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00006-of-00018_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00007-of-00018_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00008-of-00018_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00009-of-00018_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00010-of-00018_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00011-of-00018_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00012-of-00018_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00013-of-00018_research.md` |
| 14 | 3407872-3670016 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00014-of-00018_research.md` |
| 15 | 3670016-3932160 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00015-of-00018_research.md` |
| 16 | 3932160-4194304 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00016-of-00018_research.md` |
| 17 | 4194304-4456448 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00017-of-00018_research.md` |
| 18 | 4456448-4683122 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h/chunk-29828d4fbffb-00018-of-00018_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-29828d4fbffb-00001-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This is a generated-style AMD GPU register bitfield header for the GC 11.0.3 SDMA0 block. It defines preprocessor constants for register field shifts and masks, not executable logic. The visible chunk is entirely C header macro data guarded by `_gc_11_0_3_SH_MASK_HEADER`.

Important symbols are the `SDMA0_*__*__SHIFT` and `SDMA0_*__*_MASK` macros. They describe bit positions and masks for SDMA0 control, status, queue, interrupt, memory translation, clock-gating, ECC/EDC, doorbell, AQL, preemption, watchdog, and queue context registers. Examples include `SDMA0_CNTL__TRAP_ENABLE_MASK`, `SDMA0_STATUS_REG__IDLE_MASK`, `SDMA0_UTCL1_PAGE__ADDR_IS_PA_MASK`, and repeated queue register groups such as `SDMA0_QUEUE0_RB_CNTL` through `SDMA0_QUEUE7_*`.

Dependencies are implicit: consumers need matching register address definitions elsewhere, plus helper macros/functions that combine masks and shifts when programming MMIO registers. This file itself includes no other headers and declares no types or functions.

Its integration role is ABI/binary-tooling relevant because these constants encode the hardware register layout expected by the AMD DRM driver. Any mismatch between masks/shifts and silicon documentation can cause incorrect MMIO programming, broken DMA queue setup, bad VM/TLB invalidation behavior, incorrect interrupt handling, or silent data corruption.

Risks are mostly maintenance and correctness risks: many repeated queue blocks are easy to update inconsistently; reserved fields are exposed as writable-looking masks; wide masks use `L` suffix, so call sites should avoid signed-width assumptions; address fields often require alignment shifts such as `0x2` or `0x5`; and the chunk ends mid-definition at `SDMA0_QUEUE7_RB_AQL_CNTL__AQL_PACKET_SIZE__SHIFT`, so this is only a partial view of the file.

Study notes: read this alongside the matching GC 11.0.3 register-offset header and SDMA driver implementation. Pay attention to common patterns: `_SHIFT` gives the low bit, `_MASK` gives the already-positioned field mask, queues 0-7 mostly mirror one another, and UTCL1/XNACK/IOV fields are especially relevant to GPUVM fault handling and virtualization.

### Chunk 2: `chunk-29828d4fbffb-00002-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 11.0.3 SDMA hardware. It provides `#define` constants for register field shifts and masks, mostly for `SDMA1` plus the tail of `SDMA0_QUEUE7`. There is no executable logic; consumers use these symbols to compose, update, or decode MMIO register values.

Important symbol families visible here:

- `SDMA1_CNTL`, `SDMA1_CNTL1`, `SDMA1_POWER_CNTL`, `SDMA1_FREEZE`: global SDMA1 control, interrupt enables, preemption, polling, low-power, and freeze/preempt state bits.
- `SDMA1_STATUS*_REG`: hardware idle, queue, exception, outstanding request, interrupt, and command status fields.
- `SDMA1_UTCL1_*`: UTCL1 page, invalidation, read/write status, timeout, watermark, and XNACK fault fields.
- `SDMA1_QUEUE_STATUS0`, `SDMA1_QUEUE_RESET_REQ`, `SDMA1_STATUS5_REG`: queue-wide enable/status/reset/page-exception tracking for queues 0-7.
- `SDMA1_QUEUE{0..7}_*`: repeated per-queue ring buffer, indirect buffer, doorbell, CSA, scheduling, AQL, preemption, and mid-command save/restore fields.
- `*_BASE`, `*_BASE_HI`, `*_RPTR`, `*_WPTR`, `*_ADDR_LO/HI`: address/pointer register fields, with visible alignment constraints encoded by shifts/masks, e.g. low address fields often shift by `0x2` or `0x5`.
- `*_AQL_CNTL`: AQL enable, packet size, packet step, mid-command preemption, restore, and overlap bits.
- `*_MIDCMD_DATA0..10` and `*_MIDCMD_CNTL`: full-width mid-command state payload fields plus validity/copy/split/preempt control.
- `SDMA1_EDC_*`, `SDMA1_FED_STATUS`: error detection/correction status, counters, and clear bits.
- `SDMA1_GPU_IOV_VIOLATION_LOG*`: SR-IOV/IOV violation status and initiator metadata fields.

Dependencies are purely preprocessor-level. This header depends on C consumers interpreting `*_SHIFT` and `*_MASK` consistently with AMD register access helpers elsewhere. The masks are 32-bit-style constants with `L` suffixes, including high-bit masks such as `0x80000000L`; users must avoid signedness surprises when combining or comparing these values.

Integration role: this file is ABI/binary-tooling relevant because it codifies hardware register layout. Driver code can use these definitions to safely set individual fields without hard-coded bit positions. Debug tools, register dumps, firmware interaction code, and queue management paths may also rely on these names matching the hardware specification.

Risks and caveats:

- The chunk starts mid-definition and ends truncated at `#define SDMA1_QUEUE7`, so the complete file context, include guards, and remaining Queue7 fields are not visible.
- The repeated queue blocks are mechanically similar but not perfectly identical: for example `SDMA1_QUEUE0_CONTEXT_STATUS` includes `USE_IB`, while queue 1+ blocks shown do not expose that field in the same visible definition set.
- Reserved masks are present and should not be casually written unless the hardware programming guide requires it.
- Address and pointer fields encode alignment in their masks; using unshifted raw addresses without respecting `*_SHIFT`/`*_MASK` can silently drop low bits.
- These constants describe layout only; valid sequencing for freeze, preempt, reset, doorbell, or UTCL1 invalidation is not visible in this chunk.

Study notes: read this as a register map, not normal hand-written logic. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; values should be shifted into position and masked before writing, while reads should be masked then shifted down. The queue sections are the main structural motif: each SDMA1 queue has ring buffer setup, IB setup, context status, doorbell, schedule, AQL, and mid-command state registers.

### Chunk 3: `chunk-29828d4fbffb-00003-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 11.0.3. It defines `__SHIFT` and `_MASK` macros for hardware register fields, mainly SDMA, GRBM, CP, and PA blocks. There is no executable logic here; its purpose is to let driver code construct, update, and decode 32-bit MMIO register values without hardcoding bit positions.

Important visible register groups:

- `SDMA1_QUEUE7_*`: queue 7 doorbell, CSA address, scheduling, preemption, AQL, write-pointer polling, and mid-command save/restore fields.
- `SDMA0_*` / `SDMA1_*` hypdec blocks: microcode address/data, VM context, active function ID, virtual reset, context register type masks, public register type masks, and F32 control.
- `SDMA0_PERFCNT_*`, `SDMA1_PERFCNT_*`, `SDMA*_PERFCOUNTER*`: performance counter configuration, selection, result control, and low/high counter readback fields.
- `GRBM_*`: graphics register bus manager status, soft reset, read/write error reporting, trap registers, power control, scratch registers, invalid pipe diagnostics, and per-SE busy status.
- `CP_*`: command processor CPC/CPF/CP status, busy/stalled diagnostics, ring/read pointer state, queue/ROQ thresholds, command indexed access, interrupt debug status, and private violation address fields.
- `VGT_*` and `IA_UTCL1_STATUS_2`: beginning of PA/VGT/IA status and FIFO depth definitions.

Dependencies are implicit preprocessor consumers in AMDGPU kernel code. These macros are typically paired with register offset headers and helper macros that apply masks/shifts for `RREG32`/`WREG32` style access. This file alone does not define register addresses, types, accessors, or validation.

Integration role: it is ABI/binary-tooling relevant because the numeric masks encode the hardware register layout. Driver initialization, reset paths, VM handling, SDMA queue management, debugging, perf counter collection, and hang diagnostics may depend on these constants matching silicon documentation exactly.

Risks:

- Constants are hand- or generator-derived hardware truth; incorrect masks/shifts can silently program wrong bits.
- Many fields are duplicated between `SDMA0` and `SDMA1`; copy/paste or generation drift would be hard to detect by compilation alone.
- Several masks cover reserved bits, e.g. `RESERVED*`; driver code should avoid writing reserved fields unless required by hardware docs.
- Full-width masks use `0xFFFFFFFFL`; consumers should be careful with signedness and integer width when combining values.
- The chunk begins and ends mid-file, so include guards, generation metadata, adjacent register definitions, and any naming context are not visible.

Study notes: read macro names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. To set a field, shift the value by `SHIFT` and mask with `MASK`; to decode, mask then shift back. The GRBM and CP status fields are especially useful for learning GPU hang/debug paths, while SDMA queue fields show how ring buffers, doorbells, VM context, preemption, and AQL controls are represented at the register level.

### Chunk 4: `chunk-29828d4fbffb-00004-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

Partial view of an AMD GPU ASIC register bitfield mask header for GC 11.0.3. The chunk defines C preprocessor constants for register field shifts and masks, grouped by hardware `addressBlock` comments. It contains no functions, types, storage, or runtime logic; its role is ABI-adjacent hardware interface metadata used by driver code to compose, decode, and test 32-bit register values.

Important visible symbol families:

- Geometry/front-end and UTCL1 control: `WD_CNTL_STATUS`, `WD_UTCL1_CNTL`, `IA_UTCL1_CNTL`, `WD_UTCL1_STATUS`, `IA_UTCL1_STATUS`, `VGT_SYS_CONFIG`, `GE_RATE_CNTL_*`, `GE_PRIV_CONTROL`, `VGT_RESET_DEBUG`.
- Shader queue/config/debug: `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_RANDOM_WAVE_PRI`, `SQ_DSM_CNTL*`, `SQ_CMD`, `SQ_IND_INDEX`, `SQ_WATCH[0-3]_*`, `SQC_MISC_CONFIG`.
- Shader export/SPI/SX debug: many `SX_DEBUG_BUSY*` masks, `SX_DEBUG_1`, `SPI_DEBUG_BUSY`, `SPI_*LIFETIME*`, `SPI_LB_*`, `SPI_GDS_CREDITS`, trap-screen base/min registers.
- Texture processor: `TD_CNTL`, `TA_CNTL`, `TA_CNTL_AUX`, `TA_STATUS`, scratch/status/control fields.
- Global Data Share: `GDS_CONFIG`, `GDS_CNTL_STATUS`, protection fault registers, EDC counters, DSM/error-injection controls.
- Depth buffer/render backend: `DB_DEBUG*`, stutter controls, FIFO depths, watermarks, credit limits, exception controls.

Dependencies are purely preprocessor-level. Consumers must include the companion address/register-offset header or otherwise know register addresses; this file only supplies field positions and masks. The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives bit position and `REGISTER__FIELD_MASK` gives the already-positioned bit mask, usually with `L` suffix.

Integration role: this header lets AMD DRM code set or inspect hardware fields without hard-coded magic numbers. It is especially relevant to low-level initialization, debugging, fault reporting, clock/power gating toggles, performance counters, and hardware workarounds.

Risks and caveats:

- This chunk begins mid-definition and ends truncated at `DB_DEBUG5__DISABLE_TILE_CACHE_PREFETCH__SHIFT`, so the file cannot be fully understood from this excerpt alone.
- Many fields are debug, reset, clock-gating, cache, fault, or error-injection controls; incorrect use could disable optimizations, mask faults, inject errors, or alter GPU pipeline behavior.
- Several registers use full-width masks such as `0xFFFFFFFFL`; consumers need correct integer width handling.
- Repeated patterned registers, such as `SQ_WATCH0` through `SQ_WATCH3` and `SPI_WF_LIFETIME_*`, are easy to misuse by copy/paste if index-specific behavior exists elsewhere.

Study notes: read this as generated hardware documentation encoded for C. The key skill is pairing each `_MASK` with its `_SHIFT` and using existing driver helpers for field packing/extraction rather than open-coded shifts. Address-block comments are useful landmarks: `gc_sqdec` for shader queue/SQC, `gc_shsdec` for SPI/SX shader interface, `gc_tpdec` for texture, `gc_gdsdec` for GDS, and `gc_rbdec` for render/depth backend.

### Chunk 5: `chunk-29828d4fbffb-00005-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

Partial view of an AMD GPU register shift/mask header for GC 11.0.3. The chunk contains preprocessor `#define`s only: each register field is represented by a `__SHIFT` constant and a corresponding `_MASK` constant for packing/unpacking 32-bit MMIO register values.

Purpose: provide bitfield metadata for low-level AMD DRM code that programs or reads GPU blocks. No functions, types, includes, or executable logic are visible.

Important visible register groups:
- `DB_*`: depth buffer/debug and fine-grain clock-gating controls, FIFO depths, backend disable/redundancy, address/backend layout.
- `CB_*`: color buffer hardware controls, DCC configuration, cache eviction, memory arbitration, FGCG override.
- `GCEA_*`: large set of graphics client/SDP arbitration, DRAM/IO client-to-group maps, priority coefficients, virtual channel credits/reserves, MAM controls, EDC/DSM error counters and injection controls, probe/error status.
- `SPI_*`: queue/event and export throttle controls.
- `RMI_*`: RMI general control/status, subblock status, crossbar config, UTCL1 controls, formatter controls.

Dependencies and integration role:
- This file is a C preprocessor ABI surface for hardware register access. Call sites can combine masks and shifts with register read/write helpers.
- Address-block comments such as `gc_gceadec`, `gc_gceadec2`, `gc_gceadec3`, `gc_spipdec2`, and `gc_rmi_rmidec` divide the visible constants by hardware block.
- The constants encode hardware layout, not policy. Any driver behavior using them depends on separate source files not included in this chunk.

Risks:
- Bit definitions are highly sensitive: a wrong mask or shift can silently program unrelated hardware fields.
- Many masks cover high bits, e.g. `0x80000000L` and `0xC0000000L`; users should keep operations unsigned-width-safe.
- Repeated patterned fields, especially `CID0`-`CID31`, virtual-channel reserves, and read/write twins, are easy to mechanically mistype.
- Several fields are named `RESERVED`, `SPARE`, or error-injection related; writing them without documented hardware guidance is risky.
- This chunk begins and ends mid-file, so the first and last register definitions are incomplete in this view.

Study notes:
- Read macros as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`.
- For field extraction, the intended pattern is `(value & MASK) >> SHIFT`.
- For field construction, use `(field << SHIFT) & MASK`.
- The visible file is best treated as generated or vendor-derived register metadata; edits should be mechanical and verified against the authoritative register spec.

### Chunk 6: `chunk-29828d4fbffb-00006-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

**Purpose:** Partial generated-style AMD GPU register bitfield header for GC 11.0.3. This chunk defines `#define` constants for register field shifts and masks, mostly for graphics memory interface, VM/TLB, ATC, cache, invalidate, fault, clock/power, and virtualization-related control/status registers.

**Important symbols/configuration:** The file uses a consistent naming scheme: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Visible address blocks include `gc_pmmdec`, `gc_utcl1dec`, `gc_gcvmsharedpfdec`, `gc_gcvml2pfdec`, `gc_gcatcl2dec`, `gc_gcl2tlbpfdec`, `gc_gcvmsharedvcdec`, and `gc_gcvml2vcdec`. Major groups include `RMI_SCOREBOARD_*`, `RMI_XBAR_ARBITER_CONFIG*`, `UTCL1_*`, `GCMC_VM_*`, `GCVM_L2_*`, `GC_ATC_L2_*`, `GCL2TLB_TLB0_STATUS`, `GCUTC_GPUVA_VMID_TRANSLATION_ASSIST_*`, `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL`, and many `GCVM_INVALIDATE_ENG*_REQ/ACK/SEM` registers.

**Dependencies:** This chunk has no includes, functions, types, or executable logic. It depends on consumers knowing the corresponding register addresses from companion ASIC register headers and using these masks with MMIO register read/write helpers elsewhere.

**Integration role:** These macros are ABI/binary-tooling-relevant hardware definitions: driver code can compose register values, extract status fields, configure VM contexts, issue TLB/cache invalidations, manage protection fault behavior, and inspect GPU VM/cache state without hard-coding bit positions. Repeated invalidate-engine and context macros indicate hardware supports multiple VM contexts and invalidation engines with identical field layouts.

**Risks:** Since this is low-level hardware metadata, any incorrect mask or shift can silently program the wrong bit and cause hangs, bad VM invalidation, missed protection faults, or broken virtualization behavior. Many fields are one-bit control/status flags, but others are packed multi-bit fields; callers must shift values before masking and avoid writing reserved bits. The chunk begins and ends mid-file, so nearby guard macros, companion addresses, and complete final definitions are not visible.

**Study notes:** Treat this as a generated register schema, not hand-authored logic. Focus on recurring patterns: `*_CNTL` registers configure behavior, `*_STATUS` report state/errors, `*_REQ` submits invalidation requests, `*_ACK` reports completion, and `*_ADDR_*` split 64-bit-ish page/frame addresses into low/high registers. The GCVM protection fault and context registers are especially important for GPU virtual memory fault handling and page table setup.

### Chunk 7: `chunk-29828d4fbffb-00007-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

Partial chunk of an AMD GC 11.0.3 register mask header. It contains C preprocessor constants for register field shifts and masks, used by low-level AMDGPU DRM code to compose, decode, and update GPU MMIO/register values. This chunk is data-only: no functions, structs, includes, or executable logic are visible.

Important symbol groups:

- `GCVM_INVALIDATE_ENG*_ADDR_RANGE_*`: per-engine address range fields for VM/TLB invalidation engines 1-17. Low registers split `S_BIT` at bit 0 and logical page low bits at bits 1-31; high registers expose a 5-bit high-page field.
- `GCVM_CONTEXT*_PAGE_TABLE_BASE_ADDR_*`, `START_ADDR_*`, `END_ADDR_*`: VM context 0-15 page-table base/start/end address fields. Base entries use full 32-bit low/high values; start/end logical page numbers use full low32 plus 4 high bits.
- `GCVM_L2*_PTE_CACHE_FRAGMENT_SIZES`: global and context 0-15 PTE cache fragment configuration with `SMALLK`, `BIGK`, and `BANK_SELECT` fields.
- `GCVML2_*`, `GCMC_VM_L2_*`, `GCUTCL2_*`, `GC_ATC_L2_*`, `GCL2TLB_*`: L2/ATC/TLB performance counter data, select, mode, config, and result-control fields. These define counter select ranges, compare values, enable/clear controls, triggers, and saturation behavior.
- `GCUTCL2_TRANSLATION_BYPASS_BY_VMID`, `GCVM_IOMMU_*`, `GCMC_VM_MARC_*`, `GCUTC_*`: translation/IOMMU/MARC controls. MARC entries are repeated for indices 0-15, with base, relocation, length, enable, readonly, and PF/VF mapping masks.
- `SPI_SHADER_*`: graphics shader-stage register fields for PS, GS/ESGS, HS/LSHS, and LS. These cover program addresses, resource registers, user data slots 0-31, request controls, checksums, meshlet dimensions/allocation, accumulator contribution fields, trap flags, CU enable masks, VGPR/SGPR counts, LDS sizes, WGP mode, exception enables, and image-op flags.
- `COMPUTE_*`: compute dispatch and shader program configuration fields, including dispatch initiator flags, dimensions/start/restart coordinates, thread counts, program/scratch/packet addresses, `PGM_RSRC1/2/3`, VMID, resource limits, CU destination/static thread management for SE0-SE7, relaunch payloads, wave restore address, user data slots 0-15, and dispatch tunnel/end markers.
- `CP_*`, `CPC_*`, `CPG_*`, `CPF_*`: command processor control/error fields, including CU mask address/control, wait timing, interrupt metadata, GFX error bits, UTCL1 controls, AQL status, and ring buffer base/control fields. The chunk ends mid-definition at `CP_RB0_CNTL__TMZ_MATCH_MASK`, so this section is incomplete.

Dependencies and integration role: this header is meant to be included by AMDGPU hardware programming code alongside matching register offset headers. Driver code can pair these `__SHIFT` and `_MASK` constants with read/modify/write helpers to program GPU registers without hard-coded bit positions.

Risks and gotchas:

- This is hardware ABI-level data; incorrect masks or shifts can misprogram GPU virtual memory, shader dispatch, performance counters, or command processor state.
- Many registers are split into low/high halves. Callers must preserve alignment and combine fields correctly, especially for address/page-number registers with partial high masks such as `0xF`, `0x1F`, `0xFF`, or `0x000FFFFF`.
- Repeated per-context/per-engine/per-SE definitions invite copy/paste mistakes; visible patterns are regular but should be mechanically verified against authoritative register specs.
- The chunk starts and ends in the middle of the file, so surrounding guard macros, includes, licensing, and adjacent definitions are not visible here.

Study notes: this file is best read as a register-field dictionary. Focus on the naming pattern: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the writable/readable field mask. The visible chunk spans VM invalidation/context setup, L2/TLB/IOMMU controls, shader-stage programming, compute dispatch setup, and command processor diagnostics/control.

### Chunk 8: `chunk-29828d4fbffb-00008-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for the GC 11.0.3 graphics IP. It defines `#define` constants for register field shifts and masks, mostly for command processor, graphics/compute queue management, interrupts, doorbells, context save/suspend, debug, ECC/EDC, UTCL1 fault status, DMA watchpoints, and SPI arbitration/debug controls.

Important symbol patterns:

- Every visible symbol follows `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Values are 32-bit register bit positions and masks, usually suffixed with `L`.
- Many register groups are duplicated by instance or role:
  - Ring buffer controls: `CP_RB_CNTL`, `CP_RB0_CNTL`, `CP_RB1_CNTL`, `CP_GFX_HQD_CNTL`, `CP_HQD_PQ_CONTROL`.
  - Read/write pointer and base address fields: `*_BASE`, `*_BASE_HI`, `*_RPTR`, `*_WPTR`, `*_ADDR`, `*_ADDR_HI`.
  - Interrupt enable/status pairs: `CP_INT_CNTL`, `CP_INT_STATUS`, `*_RING0`, `*_RING1`, `CP_ME{1,2}_PIPE{0..3}_INT_{CNTL,STATUS}`, `CPC_INT_{CNTL,STATUS}`.
  - Compute engine fault/error signals: `CP_MEC{1,2}_F32_INTERRUPT`, `CP_MEC{1,2}_F32_INT_DIS`.
  - HQD/MQD queue registers: `CP_GFX_HQD_*`, `CP_HQD_*`, `CP_MQD_*`, `CP_GFX_MQD_*`.

Key functional areas visible:

- **Ring buffers and queues:** `RB_BUFSZ`, `RB_BLKSZ`, `RB_RPTR`, `RB_WPTR`, `RB_BASE`, `RB_EXE`, `KMD_QUEUE`, and `DOORBELL_*` fields describe command queue/ring setup and host notification paths.
- **Doorbell handling:** `CP_RB_DOORBELL_CONTROL`, `CP_HQD_PQ_DOORBELL_CONTROL`, `CP_RB_DOORBELL_RANGE_*`, and `CP_RB_DOORBELL_CLEAR` encode doorbell offsets, enable/hit bits, source selection, and range limits.
- **Interrupt routing/status:** interrupt fields cover ECC, GPF, WRM timeout, privileged register/instruction violations, opcode/reserved-bit errors, timestamps, dequeue requests, suspend/resume, and generic interrupt slots.
- **Preemption/suspend/context save:** `CP_VMID_PREEMPT`, `CP_VMID_STATUS`, `CP_SUSPEND_*`, `CPC_SUSPEND_*`, and `CP_GFX_HPD_*` expose fields for VMID preemption, suspend/resume requests, context-save memory layout, and queue state.
- **Debug and reset:** `CP_DEBUG`, `CP_CPF_DEBUG`, `CP_CPC_DEBUG`, `CP_SOFT_RESET_CNTL`, and related busy hysteresis registers provide low-level control over debug bus behavior, clock gating overrides, pipeline reset behavior, and busy thresholds.
- **ECC/EDC/fault reporting:** `CP_ECC_FIRSTOCCURRENCE`, `GB_EDC_MODE`, `CC_GC_EDC_CONFIG`, `*_UTCL1_STATUS`, and `*_UTCL1_ERROR` define error capture and fault status fields.
- **SPI block transition:** the chunk enters `addressBlock: gc_spipdec`, defining SPI arbitration and per-VMID debug/trap controls, then `addressBlock: gc_cpphqddec`, defining CP HQD/HQD queue descriptor controls.

Dependencies are implicit: this header contains only preprocessor constants and depends on consumers to combine masks/shifts correctly when programming MMIO registers. It likely pairs with address-definition headers for register offsets, but those are not visible in this chunk. There are no functions, structs, includes, or runtime code in the visible content.

Integration role: this file is ABI/binary-tooling-relevant because these constants define the bit layout used by the AMD DRM driver when programming GC 11.0.3 hardware registers. Incorrect values would directly affect GPU queue setup, interrupt handling, reset paths, fault reporting, and context management.

Risks and caveats:

- The chunk starts mid-file and ends mid-definition at `CP_HQD_DEQUEUE_REQUEST__DEQUEUE_REQ__SHIFT`, so surrounding include guards, generation metadata, earlier register blocks, and later fields are unavailable.
- These constants are hardware-contract data; manual edits are high risk unless regenerated from the authoritative register specification.
- Many fields have similar names across GFX, MEC, CPC, CPF, CPG, ring, and HQD contexts. Using the wrong instance-specific macro can silently program the wrong bit layout.
- Address fields often start at aligned shifts such as `0x2`, `0x3`, `0x6`, `0x7`, or `0xc`; callers must pass already-compatible addresses and preserve required alignment.
- Reserved fields are explicitly named in several registers, so consumers should avoid writing arbitrary values outside documented masks.

Study notes:

- Read this as a register schema, not normal C logic.
- Pair each `*_MASK` with its matching `*_SHIFT`; masks encode field width and position.
- Watch repeated control layouts: `RB_BUFSZ/TMZ/RB_BLKSZ/MIN_AVAILSZ/CACHE_POLICY/RB_EXE/KMD_QUEUE` appears across multiple queue/ring control registers.
- Interrupt enable and status registers intentionally mirror many bit positions, which helps map enable bits to observed fault/status bits.
- The `addressBlock` comments mark hardware sub-block boundaries and are useful landmarks when correlating with generated register address headers or driver code.

### Chunk 9: `chunk-29828d4fbffb-00009-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h` (chunk)

This chunk is a generated-style register bitfield header for AMD GC 11.0.3. It contains only preprocessor constants, mainly `__SHIFT` and `__MASK` macros, which describe how driver code packs and unpacks MMIO register fields. There is no executable logic here; the file is a hardware description layer.

Important visible symbol groups:
- `CP_HQD_*`: compute queue / HQD control, dequeue, EOP, context-save, AQL, error, and scheduler state. These define queue management fields such as `CP_HQD_HQ_SCHEDULER0__*`, `CP_HQD_EOP_CONTROL__*`, `CP_MQD_CONTROL__*`, and `CP_HQD_ERROR__*`.
- `TCP_WATCH*`: address watchpoint/debug registers with address high/low and control fields (`VMID`, `MODE`, `VALID`).
- `GDS_*`: GDS partitioning and reset control, including per-VMID base/size, GWS allocation windows, OA masks, context-switch counters, and memory clean/reset paths.
- `RAS_*`: signature capture controls and per-block signature registers, likely for reliability/debug instrumentation.
- `GUS_*`: arbitration/QoS/credit/timing knobs for IO and DRAM request paths, plus counters and error status. The repeated `GROUP0..GROUP5` fields indicate tunable per-priority-class arbitration.
- `DB_*`, `PA_SC_*`, `CB_*`, `TA_*`, `COHER_*`: depth-buffer, scissor/clip, color target masks, coherence destination, and related graphics-pipeline control fields.

Dependencies and integration role:
- Syntactically, this header depends only on the C preprocessor.
- Semantically, it is meant to be paired with register address definitions and register read/write code elsewhere in the AMDGPU stack; this file provides the field layout, not the register offsets or accessors.
- This is ABI/tooling-relevant in the hardware sense: the constants encode the contract between kernel driver code and GC 11.0.3 registers. Any mismatch changes programmed bit positions on real hardware.

Risks in this chunk:
- Many fields are duplicated across closely related registers (`*_CONTROL`, `*_STATUS`, `*_RESET*`, `*_PRI_*`), so copy/paste or generation mistakes would be hard to spot manually.
- Numerous `UNUSED`, `RSRV`, and `RESERVED_FIELD_*` macros are exposed; consumers must avoid writing undocumented bits unless explicitly required.
- Address fields use different granularities (`BASE_256B`, plain `BASE_ADDR`, shifted low/high splits), so callers must respect alignment assumptions when composing addresses.
- The chunk ends mid-definition (`PA_SC_VPORT_SCISSOR_9_BR`), so this is not a complete view of the file.

Study notes:
- The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives bit position; `REGISTER__FIELD_MASK` gives the raw mask.
- Read this file by subsystem, not linearly: `CP_HQD` for compute queues, `GDS` for shared data storage, `GUS` for memory/IO arbitration, `DB/PA_SC/CB` for graphics pipeline state.
- For driver analysis, the most behaviorally important areas in this chunk are `CP_HQD_*` and `DB_*`, because they directly affect queue execution and depth-buffer/render behavior.

### Chunk 10: `chunk-29828d4fbffb-00010-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

Partial generated-style C header defining AMD GC 11.0.3 graphics register field shifts and masks. This chunk contains only `#define` constants, no functions, types, includes, or executable logic.

Purpose: provide bitfield layout constants for programming GPU registers, using a consistent `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming scheme. These values are ABI/hardware-contract relevant: incorrect masks or shifts would cause the driver to write wrong register bits.

Important visible register groups:
- Viewport/scissor/depth: `PA_SC_VPORT_SCISSOR_10..15_*`, `PA_SC_VPORT_ZMIN/ZMAX_0..15`, `PA_CL_VPORT_*_0..15`.
- Raster/tile/VRS: `PA_SC_RASTER_CONFIG`, `PA_SC_RASTER_CONFIG_1`, `PA_SC_TILE_STEERING_OVERRIDE`, `PA_SC_VRS_*`.
- Color/depth/blend: `CB_*`, `DB_*`, `SX_*`, including blend control for MRTs `0..7`.
- Shader/interpolation: `SPI_PS_INPUT_CNTL_0..31`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_SHADER_*`.
- Geometry/draw/clipping: `VGT_*`, `GE_MAX_OUTPUT_PER_SUBGROUP`, `PA_CL_CLIP_CNTL`, `PA_SU_SC_MODE_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_CL_NANINF_CNTL`, primitive filter controls.
- The chunk ends mid-definition at `PA_CL_NGG_CNTL__VERTEX_RE...`, so that register block is incomplete in this view.

Dependencies/integration: these macros are intended to be consumed by AMD DRM driver code that packs and extracts register fields. The paired register-address header is not visible here, but the `*_sh_mask.h` pattern implies this file supplies field-level layout rather than register offsets.

Risks:
- Generated repetition makes manual edits risky; repeated structures like `SPI_PS_INPUT_CNTL_0..31`, `CB_BLEND*_CONTROL`, and viewport arrays must stay internally consistent.
- Some visible series intentionally differ: `SPI_PS_INPUT_CNTL_0..19` include `PT_SPRITE_TEX` fields, while `20..31` in this chunk do not. Consumers must not assume all indexed registers have identical fields.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` should be used with unsigned 32-bit register values to avoid signedness surprises.
- Because this is a partial chunk, file guards, generated provenance, and later definitions are unavailable and should not be assumed.

Study notes: treat this file as hardware data, not algorithmic code. The key skill is recognizing register families and using the exact mask/shift pair for field packing, typically `(value << SHIFT) & MASK`. For compiler or binary-tooling study, this is useful as an example of C preprocessor constants encoding an external binary interface: the semantic contract lives in numeric bit positions rather than control flow.

### Chunk 11: `chunk-29828d4fbffb-00011-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This chunk is a hardware register bitfield mask header for AMD GC 11.0.3 GPU blocks. It defines preprocessor constants only: each visible register field gets a `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macro. The file is likely consumed by AMDGPU DRM code that programs or decodes GPU MMIO/register packet values.

Important visible register areas include primitive/raster setup (`PA_SU_*`, `PA_SC_*`), tessellation and geometry front-end control (`VGT_*`, `GE_NGG_SUBGRP_CNTL`), depth/stencil state (`DB_*`), color buffer render target state (`CB_COLOR0` through `CB_COLOR7`), command processor controls (`CP_MEC_CNTL`, `CP_ME_CNTL`), GRBM selection (`GRBM_GFX_CNTL`), PA enhancement/debug/perf registers, and SQ shader/debug memory registers.

The macro naming is highly regular and ABI-relevant: code can construct a register value by shifting a field into its `__SHIFT` position and masking with the corresponding `__MASK`. Examples include `VGT_SHADER_STAGES_EN__PRIMGEN_EN_MASK`, `PA_SC_AA_CONFIG__MSAA_NUM_SAMPLES_MASK`, `CB_COLOR0_INFO__FORMAT_MASK`, `CP_ME_CNTL__ME_HALT_MASK`, and `SH_MEM_CONFIG__ICACHE_USE_GL1_MASK`. Many masks span full 32-bit registers, such as `*_MASK 0xFFFFFFFFL`, while others define packed subfields.

The chunk is organized partly by hardware address blocks. Visible block labels include `gc_pfvf_cpdec`, `gc_pfvf_grbmdec`, `gc_pfvf_padec`, and `gc_pfvf_sqdec`. These group command processor, graphics register bus manager, primitive/raster backend, and shader queue related register definitions.

There are repeated render-target layouts for `CB_COLOR0` through `CB_COLOR7`: base address, view, info, attributes, FDCC/DCC control, DCC base, base extension, DCC base extension, and attribute extension registers. This repetition is important for driver code that iterates color attachments while applying per-target register offsets elsewhere.

Dependencies are minimal in this visible chunk: it is pure C preprocessor data with no functions, structs, includes, or local helper macros shown. It depends semantically on companion register address headers and driver code that knows when each field is valid, but those are not visible here.

Risks are mostly register-definition risks: one wrong shift or mask silently programs the wrong hardware bits. Reserved fields such as `DB_HTILE_SURFACE__RESERVED_FIELD_*`, `PA_SC_BINNER_EVENT_CNTL_*__RESERVED_*`, and `PA_SC_ENHANCE_*__ECO_SPARE*` should be treated cautiously unless caller code has hardware guidance. The chunk begins and ends mid-file, with an incomplete first visible line and a truncated `SQ_SHADER_TBA_HI__ADDR_HI_MASK`, so this view is not sufficient to validate file guards, includes, generation metadata, or the complete SQ register definitions.

Study notes: read this as a generated hardware contract rather than hand-authored logic. The key skill is mapping a macro family to a GPU block and understanding packed register composition. For compiler or binary tooling work, these constants are useful for decoding command streams, register dumps, and driver writes into named fields, especially around shader stages, NGG, VRS, MSAA, render-target metadata compression, and CP halt/reset controls.

### Chunk 12: `chunk-29828d4fbffb-00012-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This chunk is a partial slice of an AMD GPU graphics-core register bitfield mask header for `gc_11_0_3`. It contains only preprocessor constants: `*_SHIFT` and `*_MASK` macros used to encode, decode, or test fields in memory-mapped hardware registers. The chunk starts mid-definition and ends mid-line, so file guards, includes, and surrounding register definitions are not visible here.

Important register groups visible include:

- `CP_*`: command processor/debug/DMA/EOP/fence/scratch/semaphore/indirect-buffer fields, including address low/high splits, cache policy bits, VMID, privilege, raw wait, write-confirm, and completion/status fields.
- `SPI_*`: shader processor/debug/resource reservation fields, including wave stalls, trap config, per-CU resource reservation, queue/type masks, shader resource limits, and context-save busy status.
- `DIDT_*`, `GC_EDC_*`, `GC_THROTTLE_*`, `PCC_*`, `PWRBRK_*`: droop/thermal/power throttling, EDC control, stall patterns, hysteresis, counters, overflow, and performance counter fields.
- `TCP_*`: texture/cache processor invalidate, busy status, cache controls, clock/power gating controls, and credit sizing.
- `UTCL1_*`, `GCR_*`, `PMM_*`: address translation/cache/request control, target disable, invalidation/shootdown status, credits, fault/permission controls.
- `GC_CAC_*`, `SE_CAC_*`: chip/activity counter controls, aggregate counters, indirect index/data registers, per-block weight tables, and graphics-clock cycle counters.
- `GDS_*`: global data share enhancement and restore context fields.

The file has no functions, types, or runtime logic. Its “configuration” is the hardware ABI itself: each macro fixes a bit offset and mask for a specific register field. Consumers are expected to combine these constants with register read/write helpers elsewhere, usually by shifting values into masked fields or extracting masked fields after register reads.

Dependencies are implicit rather than textual in this chunk. The macros depend on register names and layouts matching the `gc_11_0_3` hardware specification. Integration likely occurs through AMDGPU driver code that includes this generated header alongside address headers for the same IP block; this chunk itself does not show include relationships.

Risks are mostly ABI and maintenance risks. A wrong mask or shift can program the wrong hardware bit, corrupt addresses, disable security checks, alter cache coherency, break queue/DMA behavior, or misread status. Many fields are privileged or power-management-sensitive, such as `RCIU_SECURE_CHECK_DISABLE`, `TMZ`, `PRIVILEGE`, EDC/throttle controls, and clock-gating disables. Address fields often require alignment, visible from low-address shifts such as `0x2`, `0x3`, or `0x5`; callers must not pass unaligned addresses without masking/validation.

Study notes: treat this as generated register metadata, not hand-authored logic. Learn the naming convention first: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the occupied bits. Full-width fields use `0xFFFFFFFFL`; split 64-bit values commonly appear as `_LO` plus `_HI` with `_HI` often limited to `0x0000FFFFL`. Repeated families, such as `SPI_RESOURCE_RESERVE_CU_0` through `_15` or CAC weight registers, indicate per-CU or per-signal replicated hardware layout.

### Chunk 13: `chunk-29828d4fbffb-00013-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This chunk is a hardware register bitfield mask/shift header for AMD GC 11.0.3 GPU blocks. It contains only C preprocessor constants: no functions, types, includes, or executable logic are visible. The macros define how driver code should pack, extract, or test individual fields in 32-bit MMIO/register values.

Important symbol families visible:

- `*_SHIFT` and `*_MASK` pairs are the central API. Examples: `GRBM_GFX_INDEX__SE_INDEX__SHIFT` plus `GRBM_GFX_INDEX__SE_INDEX_MASK`.
- CP/command processor coherence and control: `CP_ME_COHER_*`, `CP_GFX_CNTL`, `CP_CPC_IC_OP_CNTL`.
- Geometry/frontend draw state: `VGT_PRIMITIVE_TYPE`, `VGT_INDEX_TYPE`, `GE_CNTL`, `GE_*`, `VGT_NUM_INDICES`, `VGT_NUM_INSTANCES`.
- Raster/screen trap/debug registers: `PA_SC_*TRAP_SCREEN*`, `PA_SC_SCREEN_EXTENT_*`.
- Shader/cache controls: `SQ_THREAD_TRACE_USERDATA_*`, `SQC_CACHES`, `SPI_CONFIG_CNTL*`, `SPI_WAVE_LIMIT_CNTL`, `SPI_ATTRIBUTE_RING_*`.
- GDS/global data share and streamout counters: `GDS_RD_*`, `GDS_WR_*`, `GDS_ATOM_*`, `GDS_GWS_*`, `GDS_STRMOUT_*`.
- RS64/MES/MEC command processor blocks under `addressBlock: gc_cprs64dec`: `CP_MES_*`, `CP_MEC_*`, and `CP_GFX_RS64_*`.
- Cache/memory fabric blocks: `GL1*`, `CH*`, and `GL2C*` under `gc_gl1dec`, `gc_chdec`, and `gc_gl2dec`.

Dependencies are implicit rather than included here. This header is meant to be consumed by low-level AMDGPU DRM code that already knows register addresses, MMIO access helpers, and register programming sequences. It likely pairs with corresponding register offset headers, but that pairing is not visible in the chunk.

Integration role: these macros are ABI/binary-tooling-relevant because they encode hardware register layouts. Driver code can use them to construct register writes, decode status registers, configure GPU queues/cache behavior, enable/disable interrupts, select shader engine/index broadcasting, program doorbells, and manipulate MES/MEC/RS64 control state. The `addressBlock` comments divide the file by hardware decode block and help readers map related registers to GC subunits.

Risks and sharp edges:

- A single incorrect shift or mask changes hardware behavior; there is no type safety or runtime validation.
- Many fields are split across low/high registers, especially addresses, counters, timers, and instruction pointers. Callers must preserve ordering and width assumptions.
- Repeated aperture and doorbell definitions invite copy/paste mistakes in consumers.
- Reserved/unused fields are exposed as masks in several places; writing them casually may violate hardware programming rules.
- Masks use `L` suffix constants. Consumers should be careful with signedness and width when combining with 64-bit values.

Study notes: read names as `REGISTER__FIELD_{SHIFT,MASK}`. The mask gives the positioned bit range; the shift gives the amount needed after masking or before OR-ing. Blocks such as `CP_MES_DC_APERTURE0..15`, `CP_MEC_DC_APERTURE0..15`, and `CP_GFX_RS64_DC_APERTURE*` show repeated per-aperture register layouts. Cache control/status groups (`GL1C_CTRL`, `GL1C_STATUS`, `GL2C_CTRL*`, `CHC_STATUS`) are especially useful for understanding low-level GPU memory-path diagnostics.

### Chunk 14: `chunk-29828d4fbffb-00014-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 11.0.3. It defines `*_SHIFT` and `*_MASK` macros for graphics/cache/performance-monitoring registers. There is no executable logic here; consumers use these constants to pack, extract, and update hardware register fields safely.

Important visible areas:

- `GL2C_*` and `GL2A_*`: L2 cache/control and arbitration fields, including metadata coherency, hash modes, writeback behavior, priority routing, throttling, address matching, and low-bandwidth counter selection/control.
- `GL1H_*`: GL1H arbitration, burst, credit, and status masks.
- `gc_perfddec`: performance counter data registers for many GC blocks: `CPG`, `CPC`, `CPF`, `GRBM`, `GE`, `PA_SU`, `PA_SC`, `SPI`, `PC`, `SQ`, `SQG`, `SX`, `GCEA`, `GDS`, `TA`, `TD`, `TCP`, `GL2C`, `GL2A`, `GL1C`, `CHC`, `CB`, `DB`, `RLC`, `RMI`, `GCR`, `UTCL1`, etc. Most data registers expose full-width `0xFFFFFFFFL` low/high counter fields.
- `gc_perfsdec`: performance counter select/control registers, including `*_PERFCOUNTER*_SELECT`, `*_SELECT1`, `CP_PERFMON_CNTL`, latency-stat selectors, draw-window filtering, GRBM busy-mask selectors, SQ/SQG perf controls, and SQ thread trace registers.
- `SQ_THREAD_TRACE_*`: buffer base/size, trace control, masks, token filtering, write pointer, status, counters, and dropped-counter fields.
- `TCP_PERFCOUNTER_FILTER*`: filter values and enables for texture/cache performance sampling fields such as buffer, flat, dimension, data/number format, swizzle mode, samples, opcode type, cache policy flags, compression, and request mode.

Dependencies are implicit C preprocessor consumers in AMDGPU driver code. The macros depend on matching register address definitions elsewhere, likely sibling `*_d.h` or `*_offset.h` headers, but this chunk only provides bit positions and masks. Integration role is ABI/hardware-interface critical: incorrect values would cause wrong MMIO programming, broken performance counters, invalid tracing setup, or GPU instability.

Risks:

- The file is mechanically repetitive, so manual edits are high risk. A one-bit error in a mask or shift silently changes hardware behavior.
- Some fields are multi-bit and require both shift and mask discipline, e.g. `GL2C_CTRL3__WB_OPT_BURST_MAX_COUNT_MASK`, `CPG_PERFCOUNTER0_SELECT__PERF_SEL1_MASK`, `SQ_THREAD_TRACE_CTRL__HIWATER_MASK`.
- Several register families have near-identical layouts but not always identical masks, e.g. GRBM global vs per-SE selectors, PA_SC simple selectors vs richer `PA_SC_PERFCOUNTER0_SELECT`.
- The provided chunk starts mid-definition and ends truncated at `#defi`, so file-level include guards, provenance comments, and trailing definitions are not visible.

Study notes: read these macros as hardware schema, not hand-written driver logic. The naming convention is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Register programming code typically clears `FIELD_MASK`, then ORs `(value << FIELD__SHIFT) & FIELD_MASK`. For performance work, map each `*_PERFCOUNTER*_SELECT` register to its matching `*_PERFCOUNTER*_LO/HI` data register and check whether the block also has global enable/control registers such as `CP_PERFMON_CNTL`, `SQ_PERFCOUNTER_CTRL`, or `SQG_PERFCOUNTER_CTRL`.

### Chunk 15: `chunk-29828d4fbffb-00015-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This chunk is a generated AMD GPU register field header for GC 11.0.3. It defines `#define` constants for bit shifts and masks only; there are no functions, structs, or executable logic. The visible slice starts mid-token, so the first line is truncated and should not be treated as a complete macro.

Important symbol groups include performance counter selectors for many graphics blocks: `GDS`, `TA`, `TD`, `TCP`, `GL2C`, `GL2A`, `GL1C`, `CHC`, `CHCG`, `CB`, `DB`, `RMI`, `GCR`, `PA_PH`, `UTCL1`, `GL1A`, `GL1H`, `CHA`, and `GUS`. Most use repeated fields such as `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, `CNTR_MODE`, and `PERF_MODE*`, generally mapping 10-bit selector fields at bits `0` and `0xa`, counter mode at `0x14`, and high-nibble mode fields at `0x18`/`0x1c`.

The `RLC_SPM_*` block defines streaming performance monitor control, ring buffer base/size/pointers, segment sizing, mux select address/data, accumulator RAM/control/status, pause/status, clock counts, RSPM request/return registers, and command acknowledgements. These macros are ABI-relevant for programming hardware sampling buffers and interpreting status bits such as `AccumDone`, `SpmDone`, `AccumOverflow`, `AllFifosEmpty`, and `FSMIsIdle`.

Virtualization and hypervisor-visible configuration is prominent. `RLC_GPU_IOV_*` covers VF enablement, VF doorbell status set/clear, VF masks, scheduler block/config/status, active function IDs, SDMA busy/status registers, interrupts, virtual reset requests, scratch registers, F32 control/reset/cache invalidation, and ucode access. `GCMC_VM_FB_SIZE_OFFSET_VF0` through `VF15` define per-VF framebuffer size/offset fields. These fields integrate with SR-IOV/GPU virtualization paths and must preserve VF/PF isolation semantics.

Power/frequency-related blocks include `GDFLL_*` and `GRTAVFS_*`/`GRTAVFS_SE_*`, exposing EDC hysteresis, RTAVFS address/data/control/status, target frequency/voltage, soft reset, PSM sampling, and clock control fields. The duplicated SE/non-SE variants imply per-shader-engine and global register spaces.

Command processor and firmware-loading relevant definitions appear under `gc_cphypdec`: `CP_*_UCODE_ADDR`, `CP_*_UCODE_DATA`, checksum registers, instruction/data cache base/control/op registers, MES/MEC bounds, and RS64/MES data/code base fields. These are binary-tooling relevant because they describe firmware memory windows, cache invalidation/priming controls, executable-disable bits, VMID fields, and code/data bounds.

Risks are mostly hardware-contract risks: masks and shifts must exactly match the ASIC register spec; reserved fields must be preserved by callers; and similar-looking macros are not always interchangeable. For example, some `*_SELECT1` blocks place `PERF_MODE2` at `0x18` and `PERF_MODE3` at `0x1c`, while others use the opposite naming/order. `RLC_SPM_ACCUM_CTRL__StrobeStartSpm_MASK` spans `0x000000F0` despite a single `SHIFT` label, suggesting a multi-bit field hidden behind strobe-style naming. Treat these definitions as generated truth rather than normalizing them by pattern.

Study notes: read this file alongside the matching register offset header and any AMDGPU helpers that compose fields from `*_SHIFT`/`*_MASK`. The useful mental model is “register schema,” not implementation: this chunk tells driver code how to pack/unpack MMIO register values for performance monitoring, RLC control, virtualization, firmware memory access, clock/power control, pipe steering, and hardware disable/redundancy configuration.

### Chunk 16: `chunk-29828d4fbffb-00016-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

**Purpose:** Partial generated-style AMD GPU register bitfield header for GC 11.0.3. This chunk defines `#define` constants for register field shifts and masks, mostly RLC/RLCS/GPM/SPM/SMU/IMU/doorbell/power-management/status blocks. It is not executable logic; it is ABI-like hardware interface data used by driver code to compose, mask, decode, and poll MMIO register values.

**Important symbols/configuration:**  
Defines `__SHIFT` and `_MASK` pairs for many RLC registers, including clock counters (`RLC_CLK_COUNT_STAT`, `RLC_GPU_CLOCK_*`, capture/count LSB/MSB), RLCG/RLCV/RLCP/XT doorbell ranges/control/status/data registers, power gating and residency counters (`RLC_PG_CNTL`, `RLC_AUTO_PG_CTRL`, `RLC_*_RESIDENCY_*`), CGCG/CGLS controls, WGP power status/request masks, SERDES controls/busy/status, SRM command/index/data registers, UTCL1 controls/errors/status, shader profiling (`RLC_SPP_*`), interrupt/vector controls (`RLC_GFX_IH_*`, `RLC_XT_INT_VEC_*`, `RLC_RLCS_*_INT_*`), SMU command/message/argument/safe-mode registers, IMU bootload/reset/vector fields, and RLCS decoder/status/power-brake/deep-sleep controls.

**Dependencies:**  
This chunk has no includes, functions, types, or compile-time conditionals visible. It depends only on the C preprocessor and consumers using matching register address definitions elsewhere. Naming implies paired use with generated ASIC register address headers and AMD DRM helpers that shift/mask fields before MMIO access.

**Integration role:**  
Driver code can use these constants to safely set or test individual hardware bits without hard-coding numeric positions. The file is especially relevant to low-level GPU bring-up, power management, firmware/IMU bootload sequencing, interrupt routing/clearing, doorbell programming, diagnostic status dumps, and error handling for RLC/RLCS blocks.

**Risks:**  
The chunk starts and ends mid-file; the first visible `MASK 0x00000001L` and final `RLC_RLCS_GCR_DATA_0__PHASE_1_MASK` line are incomplete, so this view alone is not independently compilable. Because these constants encode hardware ABI, incorrect masks/shifts can cause register corruption, missed interrupts, broken power-state transitions, or failed firmware boot. Many registers include reserved masks; consumers must avoid writing reserved bits unless documented by hardware programming sequences. Repeated register families have near-identical layouts, which increases copy/paste or wrong-register-use risk.

**Study notes:**  
Read this file as a register field map: each `//REGISTER` comment is followed by field shifts and masks. Full-width data registers commonly use `0xFFFFFFFFL`; narrow fields use packed bit masks. Doorbell groups repeat the same pattern for RLCG, RLCV, RLCP, and XT. Power/clock management fields are concentrated around `RLC_PG_*`, `RLC_CGCG_*`, `RLC_RLCS_*_DS_*`, and residency counter controls. Debug/status paths include `RLC_GPM_STAT`, `RLC_RLCS_GPM_STAT`, IH client status registers, UTCL1 error registers, and bootload status IDs.

### Chunk 17: `chunk-29828d4fbffb-00017-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

Partial generated-style AMD GPU register bitfield header for GC 11.0.3. This chunk defines `#define` constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. It contains no functions, structs, includes, or executable logic in the visible region.

Purpose: provide low-level bit positions and masks for programming or decoding AMD graphics-core registers in kernel driver code. The visible sections are organized by `addressBlock` comments, including `gc_pfvfdec_rlc`, `gc_pwrdec`, `gc_pspdec`, and `gc_gfx_imu_gfx_imudec`.

Important symbols/configuration:
- RLC/RLCS control and status fields: `RLC_RLCS_GCR_STATUS`, `RLC_RLCS_UTCL2_CNTL`, IMU/RLC message registers, RAM access toggles, SDMA interrupt status/info, IH control/status.
- RLC safe mode/SPM/CSIB/CP interrupt fields: `RLC_SAFE_MODE`, `RLC_SPM_*`, `RLC_CSIB_*`, `RLC_CP_*`, spare interrupt registers.
- Power/clock-gating controls: many `CGTT_*`, `ICG_*`, `GFX_ICG_*`, `SQ_*`, `TA_CGTT_CTRL`, `CB_CGTT_SCLK_CTRL`, `DB_CGTT_CLK_CTRL_0`; these expose delay, hysteresis, soft stall, soft override, perf/debug, and clock override bits.
- PSP/security/virtualization fields: `CPG_PSP_DEBUG`, `CPC_PSP_DEBUG`, `GRBM_IOV_ERROR_FIFO`, `GRBM_SEC_CNTL`, CAM remap fields, `RLC_FWL_FIRST_VIOL_ADDR`.
- GFX IMU mailbox/control surface: `GFX_IMU_C2PMSG_0` through `GFX_IMU_C2PMSG_47`, access-control fields, RLC command/data/mutex/status, SOC request/data/address, telemetry, scratch registers, interrupt controller masks/levels/edges/priorities/status, IH metadata, clock/doorbell/DPM/reset controls.
- The chunk ends mid-definition at `GFX_IMU_RLC_RAM_INDEX__INDEX__SHIFT`, so the file continues beyond this excerpt.

Dependencies: visible code depends only on the C preprocessor. The constants are intended to be consumed by driver C code or other register headers that compose register values with shifts and masks. No local helper macros are visible in this chunk.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code uses these constants to read, write, pack, and unpack 32-bit MMIO register fields for AMD GPU initialization, power management, virtualization/security handling, interrupt routing, firmware/IMU communication, and diagnostics.

Risks:
- Any wrong mask or shift can silently program the wrong hardware bit, causing hangs, power-management faults, bad interrupt routing, or security/virtualization misconfiguration.
- Many masks cover high bits such as `0x80000000L`; consumers should use unsigned-width-safe operations to avoid signed promotion surprises.
- Reserved fields are explicitly named in many registers; writers should avoid modifying them unless hardware docs require it.
- The repeated generated pattern makes manual edits risky; changes should be regenerated or cross-checked against authoritative register specs.

Study notes:
- Read each register as a 32-bit layout: `*_SHIFT` gives the low bit, `*_MASK` gives the field span.
- Common recurring fields are `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE*`, `SOFT_OVERRIDE*`, `REG_OVERRIDE`, and `PERFMON_*`, mostly tied to clock-gating behavior.
- IMU/RLC communication uses data registers plus mutex/toggle/status fields, so consumers likely need ordered handshakes rather than independent writes.
- Interrupt controller registers are flat 32-bit bitmaps for mask, level, edge, and status, while priority registers pack four 8-bit priorities per word.

### Chunk 18: `chunk-29828d4fbffb-00018-of-00018`

This chunk is the tail of a generated ASIC bitfield header for AMD GC 11.0.3. It contains only `#define` macros for register field `__SHIFT` and `__MASK` values; there is no executable logic, data structure, or test code here. Its purpose is to give low-level driver code stable symbolic names for packing/unpacking MMIO register fields without hardcoding literals.

Important visible register families:
- `GFX_IMU_*`: IMU microcontroller and bring-up control fields for RLC RAM access, fence logging, core control/status, power/reset/isolation, timer blocks `TIMER0..2`, fuse control, RAM data ports, IH gasket control, and PSP/RLC bootloader/I-RAM addressing. These macros support firmware loading, reset sequencing, timer programming, and debug/status reads.
- `GC_CAC_*` and `SE_CAC_*`: CAC identifiers, threshold control, and many accumulator registers (`ACC_*`) for different GC sub-blocks (`CP`, `EA`, `UTCL2_*`, `GE*`, `SDMA*`, `GDS*`, etc.). The chunk suggests broad hardware activity/accounting coverage via per-block 32-bit counters.
- LUT/status registers: `RELEASE_TO_STALL_*`, `STALL_TO_RELEASE_*`, `STALL_TO_PWRBRK_*`, `PWRBRK_*`, `FIXED_PATTERN_PERF_COUNTER_*`, and `HW_LUT_UPDATE_STATUS` define compact bit-packed hardware transition tables and update/error reporting.
- `RTAVFS_REG0..194`: a large AVFS/voltage-frequency tuning block with zone thresholds/enables, VF tables, intercepts, CPO clock/average dividers, PI controller coefficients, voltage override controls, FSM timing counters, ripple-counter telemetry, target/current frequency overrides, and status/error fields. This is the densest integration surface in the chunk and looks relevant to clock/power management firmware-driver coordination.
- `SQ_*`: shader-wave debug/state registers such as `SQ_DEBUG_STS_LOCAL`, `SQ_WAVE_MODE`, `SQ_WAVE_STATUS`, `SQ_WAVE_TRAPSTS`, `SQ_WAVE_GPR_ALLOC`, `SQ_WAVE_LDS_ALLOC`, PC registers, hardware IDs, TTMP registers, `EXEC`, and `M0`. These are clearly for wave inspection, trap/debug handling, and low-level shader state dump tooling.

Dependencies and integration role:
- This header depends on consumers having the matching register-address definitions elsewhere; this file only supplies field masks/shifts.
- Typical integration is with MMIO helpers/macros that combine `MASK` and `SHIFT` to extract or program fields in AMDGPU/DRM register read-write paths.
- The versioned path `gc_11_0_3_sh_mask.h` makes the contents ASIC-specific; driver code must pair it with the exact GC IP version.

Risks and cautions:
- Reserved fields are common (`RESERVED_MASK`, unused bits). Callers must preserve unknown bits during read-modify-write.
- The header is almost certainly generated; manual edits are high-risk because consistency across companion offset/enum headers matters more than any single macro.
- Several blocks are safety-critical from a hardware perspective: reset/isolation, AVFS voltage control, firmware RAM/bootloader programming, and debug/trap state. Wrong masks/shifts would cause silent hardware misprogramming.
- Naming is repetitive and machine-generated, so review should watch for copy/paste or version-sync mistakes rather than algorithmic bugs.
- Timer and comparator numbering is not obviously contiguous in this slice (`CMP0`, `CMP1`, `CMP3` appear), so consumers should follow defined symbols only, not assume missing fields exist.

Study notes:
- Read this file as a hardware ABI surface: each register field is represented by a `(name__field__SHIFT, name__field__MASK)` pair.
- The `addressBlock:` comments partition the chunk into hardware domains and are the best anchors for navigating it.
- For understanding real behavior, the next step would be to locate the matching register offset header and the driver code that uses these macros in MMIO programming/debug paths.
