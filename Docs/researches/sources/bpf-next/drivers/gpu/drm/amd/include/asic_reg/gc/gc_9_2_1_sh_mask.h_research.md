# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Chunk count: 13

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h/chunk-d0a4bfce5d42-00001-of-00013_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h/chunk-d0a4bfce5d42-00002-of-00013_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h/chunk-d0a4bfce5d42-00003-of-00013_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h/chunk-d0a4bfce5d42-00004-of-00013_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h/chunk-d0a4bfce5d42-00005-of-00013_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h/chunk-d0a4bfce5d42-00006-of-00013_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h/chunk-d0a4bfce5d42-00007-of-00013_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h/chunk-d0a4bfce5d42-00008-of-00013_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h/chunk-d0a4bfce5d42-00009-of-00013_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h/chunk-d0a4bfce5d42-00010-of-00013_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h/chunk-d0a4bfce5d42-00011-of-00013_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h/chunk-d0a4bfce5d42-00012-of-00013_research.md` |
| 13 | 3145728-3306107 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h/chunk-d0a4bfce5d42-00013-of-00013_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d0a4bfce5d42-00001-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is the beginning of an AMDGPU ASIC register bitfield header for GC 9.2.1. It contains only preprocessor constants: `*_SHIFT` and `*_MASK` macros describing bit positions and masks for GPU graphics-core registers. The file has a normal include guard, `_gc_9_2_1_SH_MASK_HEADER`, and an AMD MIT-style license header.

Important content is organized by visible `addressBlock` comments:

- `gc_grbmdec`: GRBM control/status/error/power/reset registers, including `GRBM_STATUS`, `GRBM_STATUS2`, per-shader-engine `GRBM_STATUS_SE0` through `SE3`, `GRBM_SOFT_RESET`, `GRBM_READ_ERROR`, `GRBM_WRITE_ERROR`, `GRBM_IOV_ERROR`, scratch registers, fence ranges, interrupt control, and UTCL2 invalidation range fields.
- `gc_cpdec`: command processor status, busy, stalled, ring/queue, instruction pointer, context, and micro-engine control fields. Key groups include `CP_CPC_STATUS`, `CP_CPF_STATUS`, `CP_BUSY_STAT`, `CP_STAT`, `CP_ME_CNTL`, `CP_MEC_CNTL`, queue thresholds, ROQ/STQ/MEQ/CEQ availability, read/write pointer stats, and header dump fields.
- `gc_padec`: primitive assembly / vertex / raster frontend fields, including `VGT_*`, `IA_*`, `WD_*`, `PA_CL_*`, `PA_SC_*`, shader-array configuration, UTCL1 control/status, binning event control, FIFO sizing, and enhancement/debug controls.
- `gc_sqdec`: shader queue / shader core fields, including `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_REG_CREDITS`, FIFO sizes, DSM/error-injection controls, runtime config, shader memory base/config, interrupt mask/control, UTCL1 control/status, and shader trap memory address registers.

The naming convention is consistent and ABI/tooling-relevant: each field is represented as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Driver code can combine these with register offsets from companion headers to read, write, test, or compose MMIO register values. The macros use hexadecimal integer literals with an `L` suffix for masks, including full-width values such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L`.

Dependencies are intentionally minimal: this header does not include other headers and defines no types, functions, enums, or data objects. It depends on consumers knowing the corresponding register addresses and using the macros correctly with standard C preprocessor expansion.

Integration role: this is hardware-description glue for AMDGPU low-level register programming, diagnostics, reset/idling logic, command processor control, graphics pipeline configuration, cache/TLB invalidation, and debug/error reporting. It is likely consumed by generated or hand-written driver code that uses register read/modify/write helpers.

Risks and sharp edges:

- These constants must match the GC 9.2.1 hardware specification exactly; a wrong mask or shift can silently program the wrong hardware bit.
- Some fields are reserved, obsolete, debug-only, DSM, or error-injection related; accidental use can destabilize hardware behavior.
- Several masks cover multi-bit fields, so consumers must shift values before OR-ing and should mask inputs to avoid clobbering adjacent fields.
- Full-width and sign-bit masks with `L` may interact poorly with signed arithmetic on unusual build targets; consumers should treat register values as unsigned 32-bit quantities.
- This chunk ends mid-definition at `SQC_DSM_CNTL2B`, so the file view is incomplete and no conclusion should be drawn about the final include guard closure or later register blocks.

Study notes: read this header as a register map, not executable logic. The useful workflow is to pair each `*_MASK` with its `*_SHIFT`, identify the register block by nearby comments, then find consumer code that references the macro name. Registers with `STATUS`, `BUSY`, `STALLED`, `ERROR`, `CNTL`, `RESET`, `INVAL`, and `CONFIG` prefixes are especially relevant for understanding GPU bring-up, hangs, faults, cache/TLB behavior, and command processor scheduling.

### Chunk 2: `chunk-d0a4bfce5d42-00002-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

Partial chunk of a C preprocessor hardware register field header for AMD GC 9.2.1 shader/graphics blocks. It defines `__SHIFT` and `_MASK` constants for bitfield extraction/encoding; there are no functions, structs, includes, or executable logic visible.

Important symbol groups:
- SQ/SQC: shader queue command/index/data registers, instruction encodings (`SQ_DS_*`, `SQ_EXP_*`, `SQ_FLAT_*`, `SQ_MIMG_*`, `SQ_SOP*`, `SQ_VOP*`), thread-trace token layouts, buffer/image/sampler resource descriptor words, scratch/GPR index words, and SQC I/D-cache UTCL1 control/status fields.
- SPI/SX: shader processor interpolator and shader export/debug controls, busy/status flags, CU enable masks, wave lifetime limit/status registers, load-balancer counters, GDS credits, trap-screen base/mask registers.
- TD/TA: texture data/address control, status, scratch, DSM/error-injection, anisotropy/determinism options, FIFO/busy state.
- GDS: global data share config/status, protection-fault reporting, DSM/error-injection controls, watchdog counter.
- DB/RB/GB: depth-buffer debug/configuration, cache policies, FIFO/watermarks, DFSM controls, render-backend redundancy/disable, address configuration, backend map, GPU ID, daisy chain, tile mode fields.

Dependencies are implicit: driver code must combine these macros with register address definitions and register read/write helpers elsewhere. The naming convention encodes register and field names, so consumers can set fields using masks/shifts without duplicating numeric bit layouts.

Integration role is ABI/binary-tooling relevant: these constants describe the hardware-visible bit layout of GPU registers, instruction words, resource descriptors, and trace records. Any userspace-visible debugging, register dumps, firmware interactions, or kernel programming paths that rely on these values need exact compatibility with GC 9.2.1.

Risks:
- This chunk begins and ends mid-file, so surrounding include guards, earlier/later fields, and generated-source provenance are not visible.
- Incorrect masks/shifts can silently program wrong hardware bits.
- Many fields use full-width masks like `0xFFFFFFFFL`; callers must use appropriately sized unsigned types to avoid sign/width surprises.
- Repeated register families such as `GB_TILE_MODE0..10` and `SPI_WF_LIFETIME_STATUS_0..20` are easy to update inconsistently.
- Debug/error-injection fields (`*_DSM_CNTL*`, `*_ENABLE_ERROR_INJECT*`) should be treated as sensitive low-level controls.

Study notes: read this as a hardware schema, not normal C logic. Group by prefix (`SQ`, `SPI`, `TA`, `DB`, `GB`) and pair each `FIELD__SHIFT` with its matching `FIELD_MASK`. For instruction/resource descriptor fields, the macros are useful for understanding binary encodings; for status/debug registers, they identify which bits report busy, fault, cache, arbitration, or performance state.

### Chunk 3: `chunk-d0a4bfce5d42-00003-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

**Purpose:** Partial generated-style AMDGPU register bitfield header for GC 9.2.1 shader/graphics-core registers. This chunk defines `*_SHIFT` and `*_MASK` macros used to encode, decode, and update MMIO register fields without hard-coded bit arithmetic in driver code.

**Important symbols/configuration:** The visible chunk covers graphics tiling, color backend, memory arbitration, GCEA, RMI, ATC L2, VM L2, and VM context fields. Repeated `GB_TILE_MODE11` through `GB_TILE_MODE31` expose common tile layout fields: `ARRAY_MODE`, `PIPE_CONFIG`, `TILE_SPLIT`, `MICRO_TILE_MODE_NEW`, and `SAMPLE_SPLIT`. `GB_MACROTILE_MODE0` through `15` define bank width/height, macro tile aspect, and number of banks. `CB_HW_CONTROL*`, `CB_DCC_CONFIG`, and `CB_HW_MEM_ARBITER_*` configure color-buffer cache behavior, DCC, blend/resolve optimization disables, FIFO depths, priorities, and arbitration weights. `GC_USER_RB_*` exposes render-backend redundancy/disable masks.

The `gc_ea_gceadec2` block defines GCEA performance counter control, DSM/error injection controls, TCC/XBR credits, probe mapping, SDP credit backdoor registers, and GCEA error/status bits. The `gc_rmi_rmidec` block defines RMI control/status, crossbar config, UTCL1 control, XNACK, TCIW formatter controls, scoreboard flush/invalidation status, clock control, and spare fields. The `gc_utcl2_atcl2dec` block covers ATC L2 cache control, cache data registers, status/parity, and clock-gating/power fields. The `gc_utcl2_vml2pfdec` block covers VM L2 cache control, invalidation, protection fault control/status/address registers, identity aperture/offset registers, MM grouping, bank selection, parity, and clock gating. The `gc_utcl2_vml2vcdec` block begins `VM_CONTEXT0_CNTL` through `VM_CONTEXT13_CNTL`, with identical context fields for enablement, page-table depth/block size, retry behavior, and protection fault interrupt/default policy.

**Dependencies:** No C functions, types, or includes are visible in this chunk. These macros are intended to be consumed by AMDGPU register access code together with companion register-offset headers and helper macros that apply masks/shifts.

**Integration role:** This file is ABI/binary-tooling relevant because every mask encodes hardware register layout. Driver initialization, fault handling, GPUVM setup, cache invalidation, performance/debug tooling, and low-level register dumps rely on these constants matching the ASIC specification exactly.

**Risks:** Manual edits are high risk: an incorrect mask or shift can silently program the wrong hardware bits. Some names include doubled suffixes such as `..._MASK_MASK`, which likely reflect generated field names ending in `_MASK`; tooling must treat them as intentional macro names. The chunk starts and ends mid-file, so surrounding guards, comments, earlier tile modes, and the completion of `VM_CONTEXT13_CNTL` are not visible.

**Study notes:** Read these macros as register schemas: field width is implied by `MASK`, position by `SHIFT`. Repeated context/tile/macrotile patterns are useful for spotting generation consistency, but should not be “deduplicated” in this header because downstream code expects exact symbol names. For VM fault work, focus on `VM_L2_PROTECTION_FAULT_*` and `VM_CONTEXT*_CNTL`; for cache/TLB invalidation, focus on `VM_L2_CNTL2`, `ATC_L2_CNTL*`, and `RMI_UTCL1_CNTL*`.

### Chunk 4: `chunk-d0a4bfce5d42-00004-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 9.2.1. It contains only preprocessor constants: `*_SHIFT` values and `*_MASK` values for programming or decoding GPU MMIO registers. The visible portion is focused on VM context control, VM invalidation engines, memory-controller VM aperture/location controls, and GCEA address/priority/decode controls.

Important symbol groups:

- `VM_CONTEXT14_CNTL`, `VM_CONTEXT15_CNTL`: per-VMID context enable, page table depth/block size, retry behavior, and protection fault interrupt/default enables for range, dummy page, PDE0, valid, read, write, and execute faults.
- `VM_CONTEXTS_DISABLE`: one disable bit per context `0..15`.
- `VM_INVALIDATE_ENG{0..17}_SEM`, `_REQ`, `_ACK`, `_ADDR_RANGE_LO32`, `_ADDR_RANGE_HI32`: fields for coordinating VM/TLB invalidation engines, including per-VMID request/ack masks, flush type, L1/L2 PTE/PDE invalidation bits, fault status clearing, semaphore state, and address range bounds.
- `VM_CONTEXT{0..15}_PAGE_TABLE_BASE_ADDR_*`, `_START_ADDR_*`, `_END_ADDR_*`: 32-bit low/high page directory and logical page number fields for VM page table configuration.
- `MC_VM_*`: memory-controller VM registers for MMIO base/limit, PCI MMIO enable, VGA hole, top-of-DRAM, framebuffer offset/location, system aperture defaults, steering, cacheable/local HBM ranges, XGMI LFB region sizing, and L1 TLB behavior.
- `GCEA_*`: graphics client/effective-address controls for DRAM and IO client-to-group mapping, group-to-VC mapping, lazy request accumulation, CAM depth/reorder limits, burst limits, priority aging/queuing/fixed/urgency coefficients, urgency masks, address normalization, DRAM hole handling, bank/channel/rank/chip-select decode, hash controls, and per-address-decoder selectors.

Dependencies are implicit: this header is meant to be included by AMDGPU kernel driver code alongside corresponding register offset headers. The naming convention pairs each hardware register field with a shift and mask so call sites can compose register values with bit operations or local helper macros. There are no functions, types, includes, or runtime dependencies visible in this chunk.

Its integration role is ABI/binary-tooling relevant because these constants encode the hardware register layout. Driver code that writes MMIO registers depends on these masks matching the GC 9.2.1 hardware specification exactly. The repeated engine/context patterns also suggest code elsewhere may index registers by engine or VM context while using these field definitions for packing values.

Risks and maintenance notes:

- The file is likely machine-generated; manual edits are risky because a single incorrect bit mask or shift can silently corrupt GPU VM setup, invalidation, memory aperture routing, or DRAM address decoding.
- Many fields repeat across contexts, engines, DRAM/IO, read/write, and decoder instances. Copy/paste drift is easy to miss in review.
- Several masks use high bits such as `0x80000000L` and `0xC0000000L`; consumers should avoid signedness surprises when combining values.
- This chunk starts mid-definition and ends truncated at `GCEA_IO_WR_PRI_URGENCY_MASK__CID16_MASK__SHIFT`, so completeness cannot be assessed from this view alone.

Study notes: read this as a register schema, not executable logic. The most important pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; the former gives the bit offset, the latter gives the valid field bits. For VM behavior, focus on the `VM_CONTEXT*`, `VM_INVALIDATE_ENG*`, and page-table address groups. For memory topology and performance tuning, focus on `MC_VM_*` and `GCEA_*` decode/priority groups.

### Chunk 5: `chunk-d0a4bfce5d42-00005-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 9.2.1. It defines `#define` constants for register field shifts and masks, grouped by hardware address blocks such as `gc_tcdec`, `gc_shdec`, and `gc_cppdec`. There is no executable logic here; its role is to provide stable symbolic names for packing, unpacking, and testing MMIO/register values elsewhere in the AMD DRM driver.

Important symbol patterns:

- Every register field uses paired macros:
  - `REGISTER__FIELD__SHIFT`
  - `REGISTER__FIELD_MASK`
- Masks are 32-bit constants with `L` suffix, usually matching the shifted field width.
- Full-register data fields use `0xFFFFFFFFL`, while address high fields often expose narrower masks such as `0xFFL`, `0xFFFFL`, or aligned low-address masks like `0xFFFFFFFCL`.
- The chunk starts in the middle of `GCEA_IO_WR_PRI_URGENCY_MASK` and ends in the middle of `CP_RB_VMID`, so both boundaries are partial.

Major visible register groups:

- `GCEA_*`: GCEA arbitration, priority, credit, virtual-channel reserve, latency sampling, and perf counter fields. These configure read/write priorities, burst limits, virtual channel reservations, early write-return behavior, link manager thresholds, and counter selection.
- `TCP_*`, `TC_CFG_*`, `TCI_*`, `TCC_*`, `TCA_*`: texture/cache path controls. These include invalidation/status, L1/L2 policy registers, volatile policy bits, cache/TCC sizing and control, DSM/error-injection controls, writeback invalidate completion, soft reset, and burst arbitration.
- `SPI_SHADER_*`: graphics shader program setup for pixel, vertex, geometry, hull/local shader stages. Fields cover program base addresses, VGPR/SGPR counts, priority, float mode, scratch enable, user SGPR count, exception masks, LDS size, CU enable masks, SIMD disable masks, and user-data register payloads.
- `COMPUTE_*`: compute dispatch and shader program state. Defines dispatch dimensions/start/restart, thread counts, program address, scratch base, resource registers, VMID, static CU thread management per shader engine, temporary ring sizing, relaunch/restore fields, dispatch IDs, and compute user-data slots.
- `CP_*`, `CPC_*`, `CPG_*`, `CPF_*`: command processor and ring-buffer configuration. Includes DFY control/status/data, UTCL1 controls, interrupt info/status/enables, ring-buffer base/control/read-pointer/write-pointer polling address fields, queue priority counters, fatal error controls, and device ID.

Dependencies are purely textual C preprocessor dependencies. Consumers must include this header alongside matching register-offset headers; this file only supplies field layout, not register addresses or helper functions. It likely integrates with AMDGPU register access macros that combine masks and shifts to write hardware state.

Risks:

- These constants are hardware ABI: a wrong shift or mask can program the GPU incorrectly, corrupt command submission state, mis-handle interrupts, or break cache/TLB behavior.
- Many fields are repeated with nearly identical layouts across shader stages and cache policies; copy/paste or generated-data drift is hard to spot manually.
- Some fields use high bits such as `0x80000000L`; code using signed `long` assumptions or non-32-bit casts could behave badly.
- Partial chunk boundaries mean the visible file cannot be validated for include guards, generator metadata, surrounding address definitions, or the complete `CP_RB_VMID` definition.

Study notes:

- Treat this as register-schema data, not driver policy.
- When reading users of this file, look for macros that apply `*_MASK` and `*_SHIFT` together.
- Compare related stage registers carefully: `SPI_SHADER_PGM_RSRC1_*` and `RSRC2_*` share common fields but differ in stage-specific bits.
- For ABI/binary-tooling work, preserve exact macro names and numeric values; downstream code may depend on these names directly.

### Chunk 6: `chunk-d0a4bfce5d42-00006-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a partial view of an AMDGPU ASIC register field-mask header for GC 9.2.1. It contains only C preprocessor constants: `*_SHIFT` and `*_MASK` definitions for graphics/compute command processor, shader processor input, HQD queue, power/throttle, cache/debug, and TCP watchpoint-related registers. There are no functions, structs, or executable logic in this slice.

Important symbol groups include CP ring and doorbell fields such as `CP_RB*_WPTR`, `CP_RB_DOORBELL_CONTROL`, `CP_RB_DOORBELL_RANGE_*`, and scheduler doorbells `CP_RB_DOORBELL_CONTROL_SCH_0` through `_7`; interrupt enable/status masks for graphics rings and compute MEC pipes such as `CP_INT_CNTL_RING*`, `CP_INT_STATUS_RING*`, `CP_ME{1,2}_PIPE{0..3}_INT_CNTL`, and matching `_INT_STATUS`; queue and MQD/HQD fields such as `CP_GFX_MQD_CONTROL`, `CP_HQD_PQ_CONTROL`, `CP_HQD_PQ_DOORBELL_CONTROL`, `CP_HQD_IB_CONTROL`, `CP_HQD_EOP_CONTROL`, and `CP_MQD_CONTROL`; SPI debug/resource controls such as `SPI_GDBG_*`, `SPI_RESOURCE_RESERVE_CU_*`, and `SPI_RESOURCE_RESERVE_EN_CU_*`; and GC power/throttle blocks such as `GC_CAC_*`, `GC_DIDT_*`, `GC_EDC_*`, and `GC_THROTTLE_CTRL`.

Dependencies are implicit: driver C code that includes this header will combine these masks/shifts with register address definitions from companion ASIC headers and MMIO/SOC register access helpers. This file provides bit layout only, not register offsets or access semantics. The naming convention encodes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which is meant for constructing or extracting bitfields in 32-bit hardware registers.

Its integration role is ABI/binary-tooling relevant because these constants describe hardware-visible register layouts. Incorrect values would cause the driver to program GPU rings, queues, interrupts, VMIDs, cache controls, throttling, or debug traps incorrectly. The repeated per-ring, per-pipe, per-CU definitions suggest the header is generated from hardware register descriptions rather than handwritten.

Risks and study notes: many fields use high-bit masks such as `0x80000000L`; consumers should use unsigned-width-safe operations to avoid sign-extension surprises. Address fields often have alignment shifts and masks, for example `*_ADDR__SHIFT 0x2`, `0x3`, `0xc`, so callers must pass already-compatible physical/GPU addresses. Several status/control fields share similar names but different semantics, such as enable vs status vs clear bits; confusing them can affect interrupts or queue state. This chunk begins mid-definition and ends mid-line at `TCP_GATCL1_CNTL__REDUCE_FIFO_DEPTH_BY_2_MASK`, so any analysis of include guards, generation metadata, full register coverage, or the completed TCP block is unavailable from this prompt.

### Chunk 7: `chunk-d0a4bfce5d42-00007-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for GC 9.2.1. It contains only preprocessor constants: each hardware register field gets a `__SHIFT` value and a corresponding `_MASK`, used by driver code to compose, extract, or update 32-bit register values without hard-coded bit arithmetic.

Important visible register groups include:

- `TCP_*`: texture/cache path controls, UTCL1 GPUVM invalidation/status, and TCP perf counter filtering.
- `GDS_*`: Global Data Share VMID base/size allocation, GWS resource ownership/reset, ordered-append masks, context switch counters, and GDS enhancement/clock-gating controls.
- `RAS_*`: reliability/availability/serviceability signature control and per-block signature registers.
- `DB_*`: depth buffer render control, depth/stencil view/info/base/clear registers, compression/decompression controls, stencil state, and HTILE metadata base.
- `PA_SC_*` / `PA_CL_*`: screen/window/clip/viewport scissors, viewport Z min/max, viewport scale/offset, clip planes, raster configuration, and raster grid controls.
- `CB_*`: color target/shader masks, blend constants, and DCC control.
- `SPI_PS_INPUT_CNTL_n`: repeated pixel-shader input interpolation/attribute controls for indices `0` through the visible part of `19`.

The naming convention is the main API surface: `REGISTER__FIELD__SHIFT` gives the bit offset, while `REGISTER__FIELD_MASK` gives the already-positioned mask. Multi-bit fields are visible in masks such as `DB_RENDER_OVERRIDE__MAX_TILES_IN_DTT_MASK`, `PA_SC_RASTER_CONFIG__SE_YSEL_MASK`, and `SPI_PS_INPUT_CNTL_0__CYL_WRAP_MASK`; single-bit fields use one-bit masks. Many repeated register families encode arrays manually, such as VMIDs `0..15`, viewport scissors `0..15`, viewport scale/offset `0..15`, and shader input controls.

Dependencies are implicit: this file depends on C preprocessor inclusion by AMDGPU source files and on matching register-address headers elsewhere. This chunk provides field layouts only, not register addresses, read/write helpers, enum values, or semantic validation. Integration likely happens through low-level MMIO/register programming paths that combine these masks with register address definitions and helper macros.

Risks are mostly ABI/hardware-contract risks. A wrong shift or mask can silently program the GPU incorrectly, causing rendering corruption, VM faults, context-switch issues, hangs, or bad performance counter data. The `L` suffix means these constants are C long integer literals; consumers should still treat register values as fixed-width 32-bit quantities. Repeated generated blocks are easy to misuse by copying the wrong index, especially for VMID, viewport, and `SPI_PS_INPUT_CNTL_n` families. Reserved/unused fields such as `UNUSED`, `SPARE`, and broad `0xFFFFFFFFL` masks should not be assumed writable without hardware documentation.

Study notes: read this as a hardware schema, not executable logic. Pair each `*_MASK` with its `*_SHIFT`; masks are already shifted into register position. The address-block comments mark major GPU units: `gc_gdspdec`, `gc_rasdec`, and `gc_gfxdec0`. For compiler/backend study, the most relevant visible areas are shader input interpolation (`SPI_PS_INPUT_CNTL_*`), viewport/clip/scissor state (`PA_*`), render target/depth state (`DB_*`, `CB_*`), and VM/context state (`GDS_*`, `TCP_UTCL1_*`).

### Chunk 8: `chunk-d0a4bfce5d42-00008-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask/shift header for the GC 9.2.1 graphics block. It contains only C preprocessor constants: no functions, types, includes, or executable logic are visible. The definitions describe hardware register field positions (`__SHIFT`) and bit masks (`_MASK`) used by driver code to compose or decode 32-bit MMIO/packet register values.

Important visible symbol groups include shader/pixel input controls (`SPI_PS_INPUT_CNTL_19` through `_31`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`), shader export formats (`SPI_SHADER_POS_FORMAT`, `SPI_SHADER_Z_FORMAT`, `SPI_SHADER_COL_FORMAT`), blend/color-buffer controls (`SX_*`, `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, `CB_COLOR0_*` through partial `CB_COLOR2_*`), depth/stencil controls (`DB_DEPTH_CONTROL`, `DB_EQAA`, `DB_SHADER_CONTROL`, `DB_ALPHA_TO_MASK`, `DB_HTILE_SURFACE`), primitive/rasterization state (`PA_CL_*`, `PA_SU_*`, `PA_SC_*`), draw and vertex geometry controls (`VGT_*`, `IA_ENHANCE`, `WD_ENHANCE`), and streamout/tessellation/geometry shader state (`VGT_STRMOUT_*`, `VGT_TESS_*`, `VGT_GS_*`, `VGT_SHADER_STAGES_EN`).

The constants follow a consistent ABI-facing naming scheme: `REGISTER__FIELD__SHIFT` gives the low bit, and `REGISTER__FIELD_MASK` gives the field mask. Many repeated register families share identical layouts, for example `CB_BLENDn_CONTROL`, `SX_MRTn_BLEND_OPT`, `CB_COLORn_INFO`, and `PA_SC_AA_SAMPLE_LOCS_*`. These are likely consumed by AMD DRM register programming code and must match hardware packet/register specifications exactly.

Dependencies are implicit rather than lexical: code using this header depends on these macro names and exact numeric values. The `L` suffix on masks makes them long integer constants; consumers should still be careful when combining high-bit masks such as `0x80000000L`, especially across 32-bit and 64-bit compilation assumptions.

Integration role: this file is a low-level register schema for the AMDGPU driver. It provides the bit layout layer used by higher-level state setup code for shaders, rasterization, blending, depth/stencil, streamout, tessellation, and render-target surface configuration. It is ABI/binary-tooling relevant because wrong shifts or masks directly produce invalid command streams or incorrect GPU state.

Risks and study notes:
- The chunk begins mid-token (`HIFT 0x0`), so the first visible line is incomplete and should not be interpreted as a valid definition.
- Some field names intentionally contain repeated `MASK`, such as `VGT_STRMOUT_CONFIG__RAST_STREAM_MASK_MASK`; this appears to encode a field named `RAST_STREAM_MASK`, not a typo visible from context.
- Reserved fields are exposed in `VGT_GS_MODE`; callers should avoid setting reserved bits unless surrounding code/specs require it.
- Repeated MRT/color-target families are easy to copy incorrectly; compare register index and field prefix when editing.
- Full-width masks like `0xFFFFFFFFL` represent entire 32-bit payload registers, addresses, or packed float/control words.

### Chunk 9: `chunk-d0a4bfce5d42-00009-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMD GFX9.2.1 register bitfield mask/shift header. It provides C preprocessor constants for packing and unpacking 32-bit GPU register fields, not executable logic. The visible portion starts mid-definition around `CB_COLOR2_ATTRIB2` and continues through color buffer, command processor, graphics pipeline, thread trace, GDS, and performance counter register fields.

Important symbol groups:

- `CB_COLOR2_*` through `CB_COLOR7_*`: color buffer target register fields for base addresses, extended address bits, mip dimensions, view slice ranges, format/number type/component swap, blending controls, DCC compression controls, CMASK/FMASK/DCC bases, and clear words.
- `CP_*`: command processor fields for EOP completion, fences, streamout/stat counters, DMA source/destination/control, coherency operations, indirect buffers, scratch registers, append buffers, semaphore wait/signal, draw/dispatch/index indirect addresses, and completion status.
- `VGT_*`, `IA_*`, `WD_*`, `PA_*`: graphics frontend and primitive assembly state such as primitive/index type, vertex index ranges, instance count, transform feedback memory, streamout filled sizes, screen extents, line stipple, and trap-screen controls.
- `SQ_THREAD_TRACE_*`, `SQC_*`: shader queue thread trace configuration, status, token/perf masks, write pointer, buffer control, cache invalidate/writeback fields.
- `GDS_*`: global data share read/write, atomic, ordered append/resource, and counter/register fields.
- `SPI_*`: shader processor interpolator/configuration and wave limit controls.
- `*_PERFCOUNTER*_LO/HI`, `*_PERFCOUNTER*_SELECT`: performance counter data and selector registers for CP, GRBM, WD, IA, VGT, PA, SPI, SQ, SX, GDS, TA/TD/TCP/TCC/TCA, CB, DB, RLC, RMI, ATC L2, and VM L2 blocks.

The file’s dependency model is macro-only: users include it alongside address headers and helper macros elsewhere in the AMDGPU driver. The constants use the common naming convention:

```c
REGISTER__FIELD__SHIFT
REGISTER__FIELD_MASK
```

Most masks are 32-bit values suffixed with `L`. Address low fields commonly mask alignment bits, for example `*_ADDR_LO` fields start at shift `0x2` or `0x3` with masks like `0xFFFFFFFCL` or `0xFFFFFFF8L`, indicating required alignment. High address fields are often limited to `0x0000FFFFL` or `0x000000FFL`, matching the visible hardware field width rather than a full 64-bit address.

Integration role: this header is ABI/binary-tooling relevant because these constants encode hardware register layouts. Driver code likely uses them when emitting command packets, programming render targets, setting up DMA/coherency operations, reading counters, or interpreting status registers. Any mismatch between these masks and the actual ASIC register spec can cause incorrect MMIO writes, broken command submission, bad cache flushes, corrupted render target metadata, or misleading performance data.

Risks and sharp edges:

- The chunk begins mid-file, so include guards, generation comments, and earlier related definitions are not visible.
- Repeated `CB_COLORn_*` blocks are mechanically similar; copy/paste or generation errors would be hard to detect by inspection.
- Several fields are marked `OBSOLETE`, `UNUSED`, or `RESERVED`; driver code should avoid treating these as stable semantic controls unless another source proves they are required.
- Typo-like names such as `Z_PASS_ACITVE` are part of the exposed macro names in this header and must be used exactly if referenced.
- Manual bit composition must apply both shift and mask consistently; using masks without respecting alignment shifts would silently produce invalid register values.

Study notes: read this file as a hardware schema, not as driver behavior. The most useful approach is to map each macro group to the corresponding GPU block: `CB` for color buffer/render target state, `CP` for command processor and synchronization, `VGT/IA/WD/PA` for graphics frontend state, `SQ/SPI` for shader execution and tracing, `GDS` for shared data/atomic resources, and `*_PERFCOUNTER` for profiling infrastructure.

### Chunk 10: `chunk-d0a4bfce5d42-00010-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for `gc_9_2_1`. It defines C preprocessor constants for register field shifts and masks, mostly for graphics-core performance monitoring, RLC control/status, power gating, clock gating, SPM sampling, and GPU virtualization counters. There is no executable logic here; its purpose is to let driver code construct and decode 32-bit MMIO register values without hard-coded bit literals.

Important symbol patterns:

- `*_SHIFT` constants give bit offsets.
- `*_MASK` constants give the field mask, usually suffixed with `L`.
- Register groups are introduced by comments such as `//CP_PERFMON_CNTL`, `//SQ_PERFCOUNTER_CTRL`, and address-block markers like `// addressBlock: gc_rlcpdec`.
- Repeated performance counter select registers appear for many GPU blocks: `CPF`, `CPC`, `GRBM`, `WD`, `IA`, `VGT`, `PA_SU`, `PA_SC`, `SPI`, `SQ`, `SX`, `GDS`, `TA`, `TD`, `TCP`, `TCC`, `TCA`, `CB`, `DB`, `RMI`, `ATC_L2`, and `MC_VM_L2`.
- RLC-related definitions cover control/status, safe mode, timers, SPM ring setup, power gating, clock/count sampling, SERDES read/write control, scratch/general registers, SMU messaging, and interrupt state.

Dependencies are implicit: this header depends on consumers knowing the matching register addresses from companion AMD ASIC register headers. The constants are meant to be paired with register names/offsets elsewhere and used with bitfield helpers or manual `(value << SHIFT) & MASK` operations. It does not include other headers in the visible chunk and defines no types, functions, enums, or structs.

Integration role: this file is ABI/binary-tooling-relevant because these masks describe the hardware programming interface for GC 9.2.1. Driver code using these definitions writes exact bit layouts into GPU registers for profiling, power management, firmware/RLC coordination, virtualization counters, and low-level diagnostics. A wrong value here can misprogram hardware even if the C code compiles.

Notable risks:

- The chunk starts mid-definition and ends with a truncated `RLC_GPM_LOG_CONT__CONT_MASK`, so this is only a partial file view.
- Many register layouts are similar but not identical. Example: some `*_PERF_SEL` fields are 8 bits, some 9 bits, some 10 bits; `TA/TD` use `0x0003FC00L` for secondary selectors, while many others use `0x000FFC00L`.
- Some paired `SELECT1` registers have mode field ordering differences, e.g. `TCC_PERFCOUNTER0_SELECT1` uses `PERF_MODE2` at shift `0x18` and `PERF_MODE3` at `0x1c`, while other blocks often name the `0x18` field `PERF_MODE3`.
- Reserved masks are explicitly defined and sometimes cover most of the register. Consumers should preserve reserved bits unless hardware documentation or existing driver code says otherwise.
- Power/clock/RLC control fields such as `RLC_PG_CNTL`, `RLC_CGCG_CGLS_CTRL`, `RLC_MGCG_CTRL`, and `RLC_SERDES_WR_CTRL` are sensitive hardware-control surfaces; accidental writes can affect GPU power state, firmware operation, or register access paths.

Study notes: read this as a hardware map, not application logic. Group constants by register prefix first, then by subsystem: CP/GRBM for command/perf control, SQ/SPI/PA/CB/DB/TCP/TCC/TCA for graphics pipeline counters, RLC/SPM for firmware-managed sampling and power control, and ATC/MC VM L2 for memory/translation performance counters. When tracing use sites, search for the full register basename, not just a field name, because field names like `PERF_SEL`, `ENABLE`, `CLEAR`, and `RESERVED` repeat heavily across unrelated registers.

### Chunk 11: `chunk-d0a4bfce5d42-00011-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield mask header for the GC 9.2.1 graphics block. It contains only preprocessor constants: `__SHIFT` and `_MASK` definitions for memory-mapped GPU register fields. The visible region covers mostly RLC, UTCL1/UTCL2, clock/power gating, semaphore/interrupt, and `gc_pwrdec` clock-gating control registers.

Important symbol groups:

- `RLC_SRM_*`: Save/restore memory control and command registers, including ARAM/DRAM address/data, GPM/RLCV command FIFO status, index-control address/data slots, busy status, and abort.
- `RLC_GPM_*`: GPM interrupt disable/force/status, general-purpose registers, and UTCL1 control for GPM threads 0-2.
- `RLC_SPM_UTCL1_*`, `RLC_GPM_UTCL1_TH*_ERROR_*`, `RLC_PREWALKER_UTCL1_*`: UTCL1 control, error capture, prewalker trigger/address/size, and busy/stall status fields.
- `RLC_CGCG_CGLS_CTRL_3D`, `RLC_CGCG_RAMP_CTRL_3D`: RLC-managed 3D clock gating / light sleep configuration, including enable bits, idle threshold, controller mode, sleep mode, ramp divider units, and delay counters.
- `RLC_SMU_COMMAND`, `RLC_SMU_ARGUMENT_*`, `RLC_SMU_CLK_REQ`: RLC-to-SMU command/argument/clock-request fields.
- `CGTS_*`: `gc_pwrdec` address block fields for shader/core clock-gating test/status/control. Repeated `CGTS_CU<N>_*_CTRL_REG` macros define per-compute-unit controls for SP, LDS, SQ, TA, SQC, TD, TCPF, and TCPI blocks.

Dependencies are purely textual C preprocessor dependencies. Consumers are expected to include this header alongside matching register-address headers and use these masks/shifts when composing or decoding 32-bit MMIO register values. There are no functions, structs, includes, or runtime logic in the visible chunk.

Integration role: this file is part of the AMD DRM register-definition layer. Driver code can write fields by shifting values according to `REGISTER__FIELD__SHIFT` and applying `REGISTER__FIELD_MASK`, or test status bits by masking register reads. The naming convention ties each field to a specific hardware register, which keeps low-level GPU setup, power management, interrupt handling, and diagnostics aligned with the ASIC register spec.

Risks and caveats:

- These constants are hardware ABI-like definitions; incorrect masks or shifts can cause bad MMIO programming, hangs, broken power management, or misleading diagnostics.
- Many fields are reserved. Driver code should preserve reserved bits unless hardware documentation explicitly says otherwise.
- Several repeated CU control definitions are nearly identical but not perfectly uniform: some TA/SQC registers include only `TA`, while others include both `TA` and `SQC`. Code should not assume every CU register has identical fields.
- The chunk starts and ends mid-file; guard macros, includes, earlier/later register groups, and complete trailing definitions are not visible here.

Study notes: read the macro names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. For example, `RLC_PREWALKER_UTCL1_TRIG__VALID_MASK` is bit 0, `VMID_MASK` covers bits 1-4, permission bits are 6-8, and `READY_MASK` is bit 31. The `CGTS_CU*` region is highly patterned and useful for understanding how AMD exposes per-CU clock-gating overrides across shader sub-blocks.

### Chunk 12: `chunk-d0a4bfce5d42-00012-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMD GC 9.2.1 register bitfield header. It defines C preprocessor `*_SHIFT` and `*_MASK` constants for hardware registers; there are no functions, structs, includes, or executable logic visible in this slice.

Important visible register groups:

- Clock-gating/throttling controls dominate the first half: `CGTT_*_CLK_CTRL`, `*_CGTT_*`, `CGTS_CU15_TCPI_CTRL_REG`, `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`, and `SQ_POWER_THROTTLE*`.
- Common CGTT pattern: `ON_DELAY` at bits `0:3`, `OFF_HYSTERESIS` at bits `4:11`, then block-specific `SOFT_STALL_OVERRIDE*`, `SOFT_OVERRIDE*`, `CORE_OVERRIDE`, `REG_OVERRIDE`, or `REG_CLK_OVERRIDE` fields in upper bits.
- Shader/compute-unit forcing registers split shader engines into halfwords: `SQ_*_CLK_CTRL__FORCE_CU_ON_SH0_MASK` is `0x0000FFFFL`, `SH1_MASK` is `0xFFFF0000L`.
- `gc_utcl2_vmsharedhvdec` defines SR-IOV/virtualization VM fields: `MC_VM_FB_SIZE_OFFSET_VF0` through `VF15`, `VM_PCIE_ATS_CNTL_VF_0` through `VF_15`, `MC_SHARED_ACTIVE_FCN_ID`, and `MC_VM_XGMI_GPUIOV_ENABLE`.
- MARC/IOMMU fields are present: `VM_IOMMU_MMIO_CNTRL_1__MARC_EN`, `MC_VM_MARC_BASE_*`, `MC_VM_MARC_RELOC_*`, `MC_VM_MARC_LEN_*`, `VM_IOMMU_CONTROL_REGISTER__IOMMUEN`, and `VM_PCIE_ATS_CNTL__ATC_ENABLE`.
- `gc_hypdec` covers hypervisor-visible microcode and virtualization control: `CP_HYP_*_UCODE_ADDR/DATA/CHKSUM`, `RLC_GPU_IOV_*`, `GRBM_*_SR_*`, CAM remap registers, timers, doorbell status/set/clear, VF masks, semaphores, SDMA status, reset requests, interrupt controls, and scratch registers.
- `gccacind` defines CAC controls, weights, accumulators, and overrides: `GC_CAC_CNTL`, `GC_CAC_WEIGHT_*`, `GC_CAC_ACC_*`, and `GC_CAC_OVRD_*`. The chunk ends mid-definition at `//GC_CAC_OVRD_TCP`, so the file continues beyond the visible text.

Dependencies are implicit: users must combine these masks/shifts with register address definitions from companion ASIC register headers and with AMDGPU register access helpers. The header itself only supplies bit layout constants.

Integration role: this file is ABI/hardware-contract data for the AMD DRM driver. Driver code can read-modify-write MMIO registers by applying these masks and shifts rather than hardcoding bit positions. Correctness depends on exact correspondence with the GC 9.2.1 hardware spec.

Risks:

- Any incorrect mask or shift can program the wrong hardware bit, especially dangerous for clock gating, power throttling, IOMMU/ATS, SR-IOV, firmware upload, or reset/doorbell controls.
- Many fields touch reserved bits; callers must preserve reserved bits during updates unless hardware documentation says otherwise.
- Constants use `L` suffixes; consumers should avoid signed-width surprises and typically operate on unsigned 32-bit values.
- Repeated VF and per-block definitions invite copy/paste mistakes in generated data or in call sites selecting the wrong VF/block index.
- This is a partial chunk, so include guards, file provenance, adjacent register definitions, and the completion of `GC_CAC_OVRD_TCP` are not visible.

Study notes: read this as a register schema, not as behavior. The most important pattern is `value = (reg & ~MASK) | ((field << SHIFT) & MASK)`, with care to preserve unrelated and reserved fields. The address block comments are useful boundaries: clock/power controls, UTCL2 VM/shared virtualization, hypervisor/RLC GPU IOV, and CAC telemetry/override registers.

### Chunk 13: `chunk-d0a4bfce5d42-00013-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

Partial view of an AMD GPU register bitfield mask header for GC 9.2.1. This chunk contains only preprocessor constants: `*_SHIFT` and `*_MASK` definitions for hardware registers, grouped by comments and address blocks. It is data/configuration source used by driver code to pack, unpack, and test fields in 32-bit MMIO or indirect-register values.

Important visible areas:

- `GC_CAC_*`: clock/activity counter or weighting fields for blocks such as `TCP`, `TD`, `VGT`, `WD`, `UTCL2_ROUTER`, `UTCL2_VML2`, and `UTCL2_WALKER`. These define override select/value fields, accumulator masks, and 16-bit signal weights.
- `PCC_*`: stall pattern and throttle reincrement/decrement pattern fields. Patterns are packed into 15-bit, 3-bit, or 5-bit fields depending on register.
- `addressBlock: secacind`: `SE_CAC_CNTL`, `SE_CAC_OVR_SEL`, and `SE_CAC_OVR_VAL`, including CAC force-disable, threshold, block ID, signal ID, and full-width override fields.
- `addressBlock: sqind`: shader queue debug and wave state fields, including `SQ_DEBUG_STS_*`, `SQ_WAVE_MODE`, `SQ_WAVE_STATUS`, trap status, hardware ID, GPR/LDS allocation, instruction buffer status, PC/instruction words, TTMP registers, `M0`, `EXEC`, and interrupt word encodings.
- `addressBlock: didtind`: DIDT and EDC control fields for `SQ`, `DB`, `TD`, and `TCP`, with repeated register layouts for control, tuning, stall control, auto-release, stall patterns, MPD scale factors, throttle controls, weights, EDC controls, EDC stall delays, event counters, min/max power, and thresholds.

Dependencies are implicit C preprocessor consumers. This file itself includes no functions, structs, includes, or executable logic in the visible chunk. Integration is by name convention: driver code can combine register values using symbols like `DIDT_SQ_CTRL0__DIDT_CTRL_EN_MASK` and `DIDT_SQ_CTRL0__DIDT_CTRL_EN__SHIFT` rather than hard-coded bit positions.

Risks and care points:

- Values are hardware ABI: changing masks or shifts can silently break register programming, debug decoding, power throttling, interrupts, or wave-state inspection.
- Many register families intentionally repeat layouts across blocks (`SQ`, `DB`, `TD`, `TCP`); copy/paste-looking duplication should not be refactored without validating generated-header conventions.
- Some fields occupy high bits, e.g. `0xC0000000L`, `0xE0000000L`, `0xFFFF0000L`; consumers should use unsigned-width-safe operations to avoid sign-extension issues.
- The visible chunk starts mid-definition (`VRD_TCP__OVRRD_SELECT__SHIFT` appears without its leading `#define` in the prompt), so this is a partial view and should not be treated as a complete header excerpt.

Study notes: read these macros as a register map, not hand-authored business logic. The naming pattern is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. To extract a field: mask the register value, then shift right by the matching shift. To set a field: shift left by the matching shift, mask it, and merge into the register value.
