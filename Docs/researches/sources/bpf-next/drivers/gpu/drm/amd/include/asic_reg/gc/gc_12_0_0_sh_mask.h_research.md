# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Chunk count: 17

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00001-of-00017_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00002-of-00017_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00003-of-00017_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00004-of-00017_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00005-of-00017_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00006-of-00017_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00007-of-00017_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00008-of-00017_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00009-of-00017_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00010-of-00017_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00011-of-00017_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00012-of-00017_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00013-of-00017_research.md` |
| 14 | 3407872-3670016 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00014-of-00017_research.md` |
| 15 | 3670016-3932160 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00015-of-00017_research.md` |
| 16 | 3932160-4194304 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00016-of-00017_research.md` |
| 17 | 4194304-4246090 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h/chunk-bf547969d975-00017-of-00017_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-bf547969d975-00001-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

This chunk is a C preprocessor hardware register bitfield header for AMD GC 12.0.0 SDMA0. It defines `__SHIFT` and `_MASK` macros for MMIO register fields under the visible `gc_gfx_cpwd_sdma0_sdmadec` address block. The file has an AMD MIT-style license and a header guard `_gc_12_0_0_SH_MASK_HEADER`.

Important symbols are all macros, not functions or types. The visible content covers SDMA0 global controls/status (`SDMA0_CNTL`, `SDMA0_STATUS*_REG`, `SDMA0_FREEZE`, `SDMA0_POWER_CNTL`), firmware/version/timestamp fields, cache/DCC/UTCL1 translation controls, XNACK fault reporting, SR-IOV violation logs, AQL status/control, clock gating, ECC/fault status, queue reset, and repeated queue register layouts for queues 0 through 7. Queue blocks expose ring buffer, indirect buffer, doorbell, CSA/MQD, scheduling, AQL, preemption, context status, and mid-command save/restore fields.

Dependencies are implicit: this header is meant to be included by AMDGPU driver code together with register address/offset headers. It has no runtime dependencies and no executable logic. Its integration role is ABI-like hardware description: driver code uses these constants to compose register writes and decode register reads without hard-coded bit numbers.

Key risks are correctness and completeness of bit definitions. A wrong mask or shift can corrupt reserved bits, configure an SDMA queue incorrectly, misdecode fault status, or break queue scheduling/preemption. Many address and offset fields intentionally mask off low bits, commonly with `__SHIFT 0x2` and masks ending in `...FFFCL`, so callers must preserve required alignment. Several registers expose `RESERVED` fields; write paths should avoid blindly writing full words unless the hardware programming sequence requires it. This chunk ends mid-definition at `SDMA0_QUEUE7_IB_OFFSET__OFFSET__SHIFT`, so the queue 7 block and closing guard are not visible here.

Study notes: the naming pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Field values should be shifted into position and masked consistently, preferably through existing AMDGPU register helper macros. Queues 0-7 are structurally repetitive, making them good candidates for table-driven driver logic, but the header itself intentionally stays flat macro-only for compile-time use.

### Chunk 2: `chunk-bf547969d975-00002-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 12.0.0 SDMA blocks. It contains only preprocessor constants: `__SHIFT` and `_MASK` macros describing bit positions and masks for hardware register fields. No functions, structs, or executable logic are present.

The visible range finishes `SDMA0_QUEUE7_*` definitions, then covers SDMA0 virtualization, MCU, instruction-cache, performance-counter, and power/clock-gating fields, then starts the mirrored `SDMA1_*` register field definitions. `SDMA1` coverage includes global engine controls and status registers, UTCL1/TLB/XNACK invalidation controls, ECC/error/status reporting, queue reset/status, and queue ring/IB/doorbell/context fields for queues 0 through part of queue 5.

Important macro families:
- Queue control: `SDMA1_QUEUE{0..5}_RB_CNTL`, `RB_BASE`, `RB_RPTR`, `RB_WPTR`, `IB_CNTL`, `IB_BASE_*`, `IB_SIZE`.
- Doorbells: `SDMA1_QUEUE*_DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`.
- Context/preemption: `SCHEDULE_CNTL`, `CONTEXT_SWITCH_STATUS`, `MIDCMD_CNTL`, `PREEMPT`, `CONTEXT_STATUS`.
- VM/IOMMU-like paths: `SDMA1_UTCL1_*`, `SDMA1_TLBI_GCR_CNTL`, `SDMA1_INVALID_ADDR_*`.
- Diagnostics: `SDMA1_STATUS*_REG`, `SDMA1_ERROR_LOG`, `SDMA1_GPU_IOV_VIOLATION_LOG*`, `SDMA1_FED_STATUS`.
- Performance/power: `SDMA0_PERFCNT_*`, `SDMA0_PERFCOUNTER*`, `GFX_ICG_SDMA0_CTRL`, `SDMA1_CLOCK_GATING_STATUS`.

Dependencies are implicit: consumers must include this header alongside matching register-address definitions and AMDGPU register access helpers. These masks are meaningful only when applied to the corresponding memory-mapped hardware registers. The naming convention strongly implies integration with generated AMD ASIC register headers where code uses macros such as `REG_SET_FIELD`, bitwise masking, or shifts during SDMA setup, diagnostics, reset, and queue management.

Risks:
- Hardware ABI fragility: incorrect masks or shifts can misprogram DMA rings, VM invalidation, interrupts, or doorbells.
- Many fields are repeated by queue and engine; copy/paste or generated-data errors may be hard to spot.
- Several address fields require alignment, shown by low-bit shifts such as `ADDR__SHIFT 0x2` and masks ending in `...FFFCL`.
- The prompt starts mid-definition and ends mid-definition (`SDMA1_QUEUE5_MIDCMD_DATA0__DA`), so this chunk alone is not syntactically complete.

Study notes: treat this as register metadata, not behavior. The useful way to read it is by subsystem: ring buffer setup, IB execution, doorbell signaling, context switching/preemption, VM/TLB fault handling, performance counters, and power/clock gating. For implementation work, verify any use against the matching register address header and the SDMA programming sequence in nearby AMDGPU source.

### Chunk 3: `chunk-bf547969d975-00003-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

Partial view of an AMDGPU ASIC register bitfield header for GC 12.0.0. The chunk contains only preprocessor `#define`s for register field shifts and masks, with no functions, types, includes, or executable logic visible. It is hardware-interface source: consumers use these constants to compose, extract, and test MMIO register fields.

Purpose: define bit positions and masks for SDMA1 queues, SDMA1 virtualization/performance/power control, GRBM global graphics block management, CP command processor diagnostics/status, PA/VGT geometry registers, and compute shader dispatch/resource registers.

Important symbols/configuration:
- `SDMA1_QUEUE6_*` and `SDMA1_QUEUE7_*`: ring buffer control, base addresses, read/write pointers, IB control, doorbells, CSA/MQD addresses, scheduling, AQL, context switch status, mid-command preemption state, dequeue, and context status fields.
- `SDMA1_VM_*`, `SDMA1_ACTIVE_FCN_ID`, `SDMA1_VIRT_RESET_REQ`, `SDMA1_MCU_*`, `SDMA1_IC_*`: virtualization, MCU halt/reset/debug, instruction cache base/control/operation fields.
- `SDMA1_PERFCNT_*`, `SDMA1_PERFCOUNTER*`: performance counter configuration, selection, result control, and counter data fields.
- `GFX_ICG_SDMA1_CTRL`: SDMA1 clock-gating override and hysteresis controls.
- `GRBM_*`: global status, status per shader engine, soft reset bits, read/write error reporting, interrupt enables, trap registers, scratch registers, fence ranges, clock/power controls, invalid pipe reporting, and chicken bits.
- `CP_*`: CPC/CPF/CP status, busy/stalled diagnostics, debug index/data, privilege violation address capture, ring/ROQ/STQ/MEQ counters, command index/data, interrupt debug bits, and preemption/header dump fields.
- `VGT_*`, `GE_*`, `IA_UTCL1_*`, `WD_UTCL1_*`: primitive/geometry pipeline FIFO depths, UTCL1 fault/retry/PRT status, geometry watchdog/status/control, and debug/disable fields.
- `COMPUTE_*`: compute dispatch initiator, dimensions/start/restart, thread counts, program address/resource descriptors, VMID, resource limits, CU destination masks, static thread management per SE, temporary ring size, thread trace, dispatch/threadgroup IDs, and request control.

Dependencies/integration role:
- This header is intended to be paired with matching register address definitions elsewhere; this chunk only provides field-level shifts/masks.
- Driver code can use `FIELD_PREP`/`FIELD_GET`-style helpers or explicit shift/mask operations with these constants when programming AMD GPU MMIO registers.
- The repeated queue-specific constants suggest direct integration with SDMA queue setup, scheduling, reset, error handling, and debugging paths.

Risks:
- These constants encode hardware ABI. A wrong shift or mask can silently program the wrong bits, causing hangs, failed context switches, VM faults, bad doorbells, incorrect reset behavior, or misleading diagnostics.
- Many low address fields start at shift `0x2` with masks ending in `...FFFCL`, indicating alignment-sensitive addresses; callers must not pass unaligned values without masking/encoding correctly.
- Several status/error registers use high bits such as `0x80000000L`; signedness assumptions in consumers could matter if stored in signed integer types.
- The file is highly repetitive across queues and shader engines, so copy/paste or generator drift is a realistic maintenance risk.
- Because this is a partial chunk, include guards, generation metadata, register addresses, and nearby definitions are not visible.

Study notes:
- Treat names as structured: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the already-positioned mask.
- SDMA queue blocks are useful for understanding queue lifecycle: enable RB, set base/pointers, configure IB/AQL/doorbell, observe context status, then handle preemption/dequeue/errors.
- GRBM and CP status masks are diagnostic-heavy; they are likely used in idle waits, reset paths, hang analysis, and register dump decoding.
- Compute dispatch fields map closely to shader launch state: program address, resource descriptors, thread dimensions, VMID, CU enable masks, and per-dispatch IDs.

### Chunk 4: `chunk-bf547969d975-00004-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

This chunk is a partial view of an AMD GPU GC 12.0.0 register shift/mask header. It defines C preprocessor constants for hardware register bitfields, using the consistent pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The content is data-like ABI/hardware interface material rather than executable logic.

Important visible areas include compute dispatch/programming registers, CAC/EDC/throttle controls, EA/SDP arbitration and credit controls, GCR/PMM status, GCUTCL2/GCVM MMIO and aperture controls, VM L2 cache controls, page fault status/control registers, and per-VM-context control registers. Repeated blocks such as `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL` expose identical bit layouts for multiple VM contexts. The chunk starts in the middle of `COMPUTE_REQ_CTRL` definitions and ends mid-way through invalidate semaphore definitions, so it is not a complete file view.

Dependencies are implicit: consumers must pair these masks/shifts with register address definitions from companion AMDGPU ASIC register headers. No includes, types, functions, or helper macros are visible in this chunk. The `L` suffix on masks makes the constants long integer literals, which matters for C expression typing but these are all 32-bit register masks.

Integration role is low-level driver register programming and decoding. Code elsewhere likely uses these macros when constructing MMIO writes, decoding status registers, handling VM faults, enabling/disabling cache/TLB behavior, configuring throttling/power controls, or managing virtualization fields such as `VF`, `VFID`, and VM contexts.

Risks are primarily hardware-interface correctness risks. Any incorrect shift or mask can silently program the wrong hardware bits. Many names are mechanically similar, especially CPWD versus SE SDP blocks, read versus write backdoor credit registers, and repeated context registers, so copy/paste misuse is easy. Several fields use high bits such as `0x80000000L`; consumers should use unsigned-width-safe operations when composing values. Register writes to fault, throttle, reset, cache invalidation, or clock override fields may have side effects, so call sites need sequencing and polling discipline not visible here.

Study notes: treat this as generated register metadata. First learn the naming convention, then group related registers by addressBlock comments. For debugging, the most useful visible clusters are `GCVM_L2_PROTECTION_FAULT_*` for VM fault diagnosis, `GCVM_L2_CNTL*` and invalidate controls for cache/TLB behavior, `GCVM_CONTEXT*_CNTL` for per-context VM enable/fault policy, and `GC_EDC_*` / `GC_THROTTLE_*` for power/throttle behavior.

### Chunk 5: `chunk-bf547969d975-00005-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask/shift header for GC 12.0.0. It contains only C preprocessor constants: no functions, types, or executable logic. The visible region defines field positions and masks for GCVM invalidation, VM context page table registers, GCVM/GCUTCL2 performance counters, IOMMU/translation controls, and command processor registers.

Important symbol groups:

- `GCVM_INVALIDATE_ENG*_SEM`, `GCVM_INVALIDATE_ENG*_REQ`, `GCVM_INVALIDATE_ENG*_ACK`: per-engine VM invalidation semaphore/request/ack fields for engines 0 through 17. Requests include per-VMID invalidate bits, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, protection fault clear, logging, and 4K-only invalidation.
- `GCVM_INVALIDATE_ENG*_ADDR_RANGE_LO32/HI32`: address range fields for per-engine invalidation, with low word split into `S_BIT` and logical page address bits, and high word exposing 5 upper bits.
- `GCVM_CONTEXT*_PAGE_TABLE_BASE_ADDR_*`, `START_ADDR_*`, `END_ADDR_*`: VM context 0 through 15 page table base/start/end fields. Base address fields expose full 32-bit low/high PDE values; start/end expose 32-bit low logical page number plus 4 high bits.
- `GCVM_L2*_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES`: L2 PTE cache fragment sizing fields, including small/big fragment sizes and bank selection, both global and per-context.
- `GCVML2_*`, `GCMC_VM_L2_*`, `GCUTCL2_*PERFCOUNTER*`: performance counter low/high/select/mode/config/result-control masks for GCVM L2 and GCUTCL2 units.
- `GCUTCL2_TRANSLATION_BYPASS_BY_VMID`, `GCVM_IOMMU_*`, `GCUTC_*`: translation bypass, GPU-host translation, IOMMU enable/perf optimization, default translation fault physical page settings, and component enable overrides.
- `CP_*`, `CPC_*`, `CPG_*`, `CPF_*`: command processor register fields covering CU mask address/control, ring buffer base/control/read/write pointer registers, interrupts, VMID reset/preempt/status, debug controls, UTCL1 controls/errors, priority counts, firmware program counter starts, suspend/resume context save controls, DDID base/control, power control, ECC/EDC status, and queue/doorbell status.

Dependencies and integration role:

- Intended to be included by AMDGPU driver code that programs MMIO/register fields using paired `__SHIFT` and `_MASK` macros.
- Depends on companion address headers or register offset definitions not visible here; this file only describes bit layout inside registers, not register addresses.
- The naming convention suggests generated ASIC register metadata used throughout low-level GPU initialization, VM management, interrupt handling, performance monitoring, and command processor setup.

Risks:

- Constants are hardware ABI: incorrect masks or shifts can corrupt GPU register programming, causing VM invalidation failures, hangs, bad interrupt handling, or memory translation faults.
- The repeated per-engine/per-context blocks are mechanically similar; manual edits are error-prone and should be avoided unless regenerated from authoritative register specs.
- Many fields touch privileged behavior: IOMMU enable, translation bypass, permission-ignore bits, interrupt disables, debug overrides, power gating, and fatal/ECC handling.
- The chunk begins mid-definition and ends mid-`CP_DDID_CNTL` block, so file-level guards, includes, and the complete final register definition are not visible.

Study notes:

- Treat each macro pair as `value << SHIFT` constrained by `MASK`; callers likely use helper macros elsewhere to set/clear fields.
- VM invalidation is a major theme: engines 0-17 share identical request/ack/address field layouts, which is useful when auditing loops or engine-indexed programming.
- VM contexts are 0-15, while invalidation engines are 0-17; do not assume these index spaces are interchangeable.
- Register groups are separated by `addressBlock` comments, which are useful landmarks for mapping masks back to hardware units.

### Chunk 6: `chunk-bf547969d975-00006-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 12.0.0. It contains only preprocessor `#define`s for register field shifts and masks, with comments grouping fields by register and `addressBlock`. It does not define functions, types, storage, or executable logic.

Important symbol families visible here:

- Command processor queue/doorbell fields: `CP_GFX_HQD_*`, `CP_HQD_*`, `CP_RB_DOORBELL_CONTROL`, `CP_HQD_PQ_DOORBELL_CONTROL`, `CP_UNMAPPED_DOORBELL`, `CP_UNMAPPED_QUEUE*`.
- MQD/HQD scheduling and queue state: `CP_MQD_CONTROL`, `CP_HQD_ACTIVE`, `CP_HQD_VMID`, `CP_HQD_PERSISTENT_STATE`, `CP_HQD_HQ_SCHEDULER0`, `CP_HQD_HQ_STATUS0`.
- DMA and memory operation controls: `CP_DMA_*`, `CP_ME_MC_*`, `CP_APPEND_*`, `CP_WAIT_REG_MEM_TIMEOUT`.
- GFX/geometry pipeline state: `VGT_*`, `GE_*`, `GRBM_*`, `COHER_DEST_BASE_*`.
- Fault/status/perf/control registers: `*_UTCL1_STATUS`, `CP_HQD_ERROR`, `GCR_*`, `PMM_CNTL2`, `CP_PIPE_STATS_*`, many 64-bit counter low/high pairs.
- Repeated low/high address pairs usually encode alignment in the low register mask/shift, e.g. fields shifted by `0x2`, `0x3`, `0x5`, `0xc`.

Dependencies are implicit: consumers need matching register-address definitions elsewhere and helper macros/functions that combine these `_SHIFT` and `_MASK` values into register writes. This file itself depends only on the C preprocessor. The `L` suffix makes masks `long` constants, which is conventional in these AMD generated headers but can matter for type promotion on unusual builds.

Integration role is ABI/hardware-facing rather than internal API. Driver code uses these constants to program MMIO/register packets for queues, doorbells, DMA, shader dispatch, geometry, cache coherency, fault handling, and performance counters. Correctness depends on exact bit positions matching the GC 12.0.0 hardware spec.

Risks and gotchas:

- This is partial chunk data: it begins mid-definition and ends mid-register (`GE_GS_FAST_LAUNCH_WG_DIM__GS_FL_`), so include guards, provenance comments, and adjacent definitions are not visible.
- Names are globally defined macros; collisions are possible if multiple ASIC headers are included without the expected include discipline.
- Several similarly named GFX vs compute queue fields differ in layout, e.g. `CP_GFX_HQD_QUANTUM` vs `CP_HQD_QUANTUM`, and `CP_GFX_HQD_DEQUEUE_REQUEST` vs `CP_HQD_DEQUEUE_REQUEST`.
- Reserved fields are exposed as masks in places; writing them incorrectly can be hardware-sensitive.
- Address fields encode alignment by omitting low bits. Callers must shift/mask consistently rather than writing raw byte addresses blindly.

Study notes: treat this file as generated register metadata. When researching usage, search for the exact register base name without `__SHIFT`/`__MASK`, then verify whether call sites use helper macros such as field setters. For behavioral understanding, group by `addressBlock` comments: CP/HQD queue management, GFX draw pipeline state, PF/VF controls, GCR/cache controls, and user/config register blocks.

### Chunk 7: `chunk-bf547969d975-00007-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

Partial header chunk containing AMD GC 12.0.0 register field shift and mask macros. It is a hardware interface definition file, not executable logic: consumers use these `#define`s to compose, extract, and test bitfields when programming GPU registers.

Purpose:
- Defines bit positions via `__SHIFT` and bit masks via `__MASK` for multiple GC/CPWD address blocks.
- Visible blocks include:
  - `gc_gfx_cpwd_cpwd_cprs64dec`: RS64/MES/MEC/GFX command processor control, interrupts, scratch, exception, local aperture, cache, and doorbell fields.
  - `gc_gfx_cpwd_cpwd_chdec`: channel arbitration, compression, credit, and status fields.
  - `gc_gfx_cpwd_cpwd_gl2dec`: GL2 cache, address matching, throttling, compression, hashing, and EA credit controls.
  - `gc_gfx_cpwd_cpwd_perfddec`: performance counter low/high data fields.

Important symbols/configuration:
- MES control: `CP_MES_CNTL__MES_*`, including icache invalidate, pipe reset/active bits, halt, and step.
- MEC RS64 control mirrors MES style: `CP_MEC_RS64_CNTL__MEC_*`.
- Doorbells: `CP_MES_DOORBELL_CONTROL1` through `6` define offset, enable, and hit bits.
- RS64 exception reporting appears for MES, MEC, PFP, and ME using fields such as `RS64_EXCEPTION_ILLEGAL_INSTRUCTION`, `MISALIGNED_ADDR`, `PAGE_FAULT`, and `INSTRUCTION_ADDR`.
- Local aperture/base/mask groups define split low/high address fields, often with low fields shifted by `0x10` and masked by `0xFFFF0000L`.
- Data cache aperture tables are repeated for indexes `0..15`, with `BASE`, `MASK`, and `CNTL` fields. `CNTL` commonly includes `VMID`, `BYPASS_MODE`, `ENABLE`, `SCOPE`, and `TEMPORAL`.
- GL2 cache control fields include DCC compression controls, cache sizing, writeback behavior, hashing, safe modes, NACK controls, and high-priority handling.
- Performance counters are exposed as full-width low/high 32-bit fields, e.g. `CPG_PERFCOUNTER*_LO/HI`, `CPC_*`, `CPF_*`, `GRBM_*`, `GE1_*`, `GE2_DIST_*`.

Dependencies:
- This chunk has no includes or type dependencies visible.
- It depends conceptually on companion register address headers or MMIO access code that reference these symbolic field names.
- Macro naming assumes the AMD register-generation convention: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Integration role:
- Provides ABI-relevant hardware constants for the AMD DRM driver stack.
- Used wherever driver code must read/write GC 12.0.0 command processor, cache, compression, aperture, interrupt, and performance-counter registers.
- Keeps bitfield layout centralized so code can avoid hard-coded shifts/masks.

Risks:
- Any incorrect mask or shift can silently program the wrong hardware bit, affecting GPU scheduling, interrupts, cache coherency, doorbells, compression, or reset/halt behavior.
- Repeated aperture and GP register patterns are easy to update inconsistently.
- Some names appear misspelled as visible source identifiers, e.g. `INSTRUTCION`; consumers must use the exact macro spelling.
- Masks use `L` suffix inconsistently near the end: `GC_EA_CPWD_PERFCOUNTER0_LO__PERFCOUNTER_LO_MASK` is shown as `0xFFFFFFFF` without `L` in this chunk.

Study notes:
- Treat this as generated hardware description data. Study by grouping macros by prefix rather than reading linearly.
- For driver usage, pair each `*_MASK` with its corresponding `*_SHIFT`; many fields are not single-bit flags.
- Compare MES, MEC, and GFX RS64 groups together: they share control/status structure but have distinct register prefixes.

### Chunk 8: `chunk-bf547969d975-00008-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 12.0.0. It defines `#define` constants for register field shifts and masks, not executable logic. The visible content starts mid-file and ends mid-definition, so this is only a partial view.

Purpose: provide symbolic bit layouts for GC/GFX MMIO registers so driver code can set, clear, encode, and decode fields without hard-coded numeric bit positions.

Important symbol groups visible:

- Performance counters:
  - Raw counter halves such as `GL2C_PERFCOUNTER*_LO/HI`, `GL2A_PERFCOUNTER*_LO/HI`, `CHC_PERFCOUNTER*_LO/HI`, `RLC_PERFCOUNTER*_LO/HI`, `GCR_PERFCOUNTER*`, `CHA_PERFCOUNTER*`.
  - Selector registers such as `CPG_PERFCOUNTER*_SELECT`, `CPC_PERFCOUNTER*_SELECT`, `CPF_PERFCOUNTER*_SELECT`, `GE1_PERFCOUNTER*_SELECT`, `GE2_DIST_PERFCOUNTER*_SELECT`, `GL2C/GL2A/CHC/GCR/CHA_PERFCOUNTER*_SELECT`.
  - Common fields include `PERF_SEL`, `PERF_SEL1/2/3`, `CNTR_MODE`, `PERF_MODE`, and `SPM_MODE`.

- Perfmon and SPM control:
  - `CP_CP_PERFMON_CNTL`, `RLC_PERFMON_CNTL`, `RLC_SPM_PERFMON_CNTL`.
  - SPM ring configuration via `RLC_SPM_PERFMON_RING_BASE_LO/HI`, `RLC_SPM_PERFMON_RING_SIZE`, `RLC_SPM_RING_WRPTR`, `RLC_SPM_RING_RDPTR`.
  - Accumulation machinery via `RLC_SPM_ACCUM_*`, including status, control strobes, mode enables, thresholds, sample counts, RAM address/data registers, and pause/status fields.

- Power, clock, and voltage-related blocks:
  - `GDFLL_EDC_HYSTERESIS_*`.
  - `XVMIN_XVMIN_WR_DATA`.
  - `GRTAVFS_*` and `RTAVFS_*` access/control/status/target frequency/target voltage fields.
  - `RLC_CLK_CNTL`, `RLC_BUSY_CLK_CNTL`, `RLC_MGCG_CTRL`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL`, `RLC_CGCG_RAMP_CTRL`, `RLC_CLK_COUNT_*`.

- RLC, firmware, and microcode access:
  - `RLC_CNTL`, `RLC_STAT`, `RLC_F32_UCODE_VERSION`.
  - `RLC_GPM_UCODE_ADDR/DATA`, `RLC_GPM_IRAM_*`, `RLC_LX6_DRAM/IRAM_*`, `RLC_SRM_DRAM/ARAM_*`.
  - CP firmware access fields such as `CP_HYP_PFP_UCODE_*`, `CP_HYP_ME_UCODE_*`, `CP_HYP_MEC1_UCODE_*`, and checksum/version registers.
  - Instruction/data cache base and control fields for `CP_PFP`, `CP_ME`, `CP_CPC`, `CP_MES`, `CP_MEC`, and GFX RS64-related registers.

- Virtualization / hypervisor / context support:
  - Address block comments identify `cpwd_hypdec`, `cpwd_cphypdec`, and `cpwd_grbm_hypdec`.
  - `RLC_HYP_SEMAPHORE_*`, `RLC_HYP_RLCG_UCODE_CHKSUM`, `CP_HYP_CONTEXT_RANGE_BASE/END`.
  - `GRBM_GFX_INDEX_SR_SELECT/DATA` and `GRBM_GFX_CNTL_SR_SELECT/DATA` expose indexed shadow-register style selection with `VF_PF` bits.

- Topology, steering, disable, and remap:
  - `GL2_PIPE_STEER_0..3`, `CH_PIPE_STEER`.
  - `GC_USER_FULL_SA_UNIT_DISABLE`, `GRBM_GC_USER_SA_UNIT_DISABLE`, `GC_USER_GL2C_DISABLE_*`.
  - `GRBM_SE_REMAP_CNTL`, `GRBM_GRBM_SA_REMAP_CNTL`.

- Doorbells and interrupts:
  - `RLC_RLCG_DOORBELL_CNTL`, `RLC_RLCG_DOORBELL_STAT`, doorbell data registers, and `RLC_RLCG_DOORBELL_RANGE`.
  - `RLC_GPM_TIMER_*`, `RLC_GPM_LEGACY_INT_*`, `RLC_INT_STAT`, `RLC_GPM_INT_DISABLE_TH0`, `RLC_GPM_INT_FORCE_TH0`.

Dependencies: no includes, functions, structs, or types are visible in this chunk. The file depends only on the C preprocessor. In practice these macros are meant to be paired with register address definitions elsewhere, but that pairing is not visible here.

Integration role: this header is part of the low-level AMD DRM register interface. It forms a source-level ABI between driver code and GC 12.0.0 hardware MMIO layouts. Callers use the `__SHIFT` and `__MASK` constants to build register values, preserve reserved bits, poll status fields, program counters, load firmware/microcode windows, and manage RLC/SPM/power-gating state.

Risks:

- Mask or shift errors directly misprogram hardware registers; there is no type checking around these macros.
- Many masks include reserved fields. Driver writes must preserve or intentionally program reserved bits according to hardware requirements.
- Several fields use full-register masks such as `0xFFFFFFFFL`, making accidental overwrite easy if callers do not read-modify-write carefully.
- Naming is mostly mechanical but not perfectly uniform, for example `COUNTER_MODE` vs `CNTR_MODE`, `PERF_MODE` ordering differences, and lowercase fields like `global_offset`.
- The `L` suffix means constants have C `long` type, whose width differs between common ABIs; kernel usage normally handles this, but external tooling should parse as 32-bit register masks.
- Chunk boundaries show an initial stray `L` and a truncated final macro, so this slice is unsuitable for standalone parsing.

Study notes: treat this as generated hardware description, not hand-authored logic. The main learning value is recognizing register families and repeated bitfield layouts: selectors pack multiple 10-bit perf event IDs plus 4-bit modes; status/control registers expose single-bit strobes and busy flags; address/data pairs implement indirect RAM or internal register access; low/high pairs split 64-bit addresses or counters into 32-bit MMIO registers.

### Chunk 9: `chunk-bf547969d975-00009-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

This chunk is a generated AMD GPU register bitfield header for GC 12.0.0. It defines `*_SHIFT` and `*_MASK` macros for register fields, mostly under RLC, RLCS, SPM/SPP, UTCL1/UTCL2, interrupt handling, IMU messaging, doorbell, residency counter, and clock/power gating control blocks. There is no executable logic here; the file is consumed by driver code that reads, writes, masks, and packs MMIO register fields.

Important symbol patterns:
- `RLC_*__FIELD__SHIFT` and `RLC_*__FIELD_MASK` encode bit positions and masks for 32-bit register values.
- Repeated full-width data fields use `DATA_MASK 0xFFFFFFFFL`.
- Address-style fields often expose 18-bit or 12-bit windows, e.g. `ADDRESS_MASK 0x0003FFFFL`, `ADDR_MASK 0x00000FFFL`.
- Status/control fields include common single-bit flags: `BUSY`, `ENABLE`, `RESET`, `ACK`, `VALID`, `INTERRUPT`, `OVERFLOW`.
- Larger grouped fields include interrupt vectors, bootload ID status, SDMA busy masks, shader profiling enables, and power residency counters.

Visible address blocks:
- `gc_gfx_cpwd_cpwd_rlcsdec`: RLCS decode-related masks, including exception/auxiliary registers, CGCG request/status, deep-sleep controls, GPM status, bootload status, CP/SPM/SDMA interrupt metadata, IMU/RLC message exchange, telemetry, mutex, RAM access, and UTCL2 busy handshake fields.
- `gc_gfx_cpwd_cpwd_pfvfdec_rlc`: PF/VF RLC-facing masks such as `RLC_SAFE_MODE`, SPM sample and interrupt controls, CSIB address/length, CP scheduler/EOF interrupt, spare interrupts.
- `gc_gfx_cpwd_cpwd_pwrdec`: power/clock-gating masks for GL2C disable, `CGTT_*_CLK_CTRL`, `GFX_ICG_*`, and related override/hysteresis fields. The chunk ends mid-definition at `GFX_ICG_GL2C_CTRL__CACHE_RAM_OVERRIDE_MASK`.

Dependencies and integration role:
- These macros depend only on the C preprocessor and are likely included by AMDGPU kernel driver source that uses companion register-offset headers.
- They form an ABI-sensitive hardware interface layer: callers must combine these masks with correct register addresses and hardware sequencing.
- The values are architecture-specific for `gc_12_0_0`; using them on another ASIC revision would risk invalid MMIO programming.

Risks:
- The chunk starts and ends mid-file, so include guards, generated-file metadata, and adjacent register definitions are not visible.
- Manual edits are high risk: a single incorrect shift/mask can corrupt reserved bits, break firmware handshakes, mis-handle interrupts, or alter GPU power/clock behavior.
- Many reserved masks are explicitly defined; driver code should avoid writing reserved bits unless hardware documentation requires it.
- Some macro names contain inconsistent casing, e.g. `CMP_power_status` versus `CMP_POWER_STATUS`, which consumers must match exactly.

Study notes:
- Treat this as register-map data, not policy or behavior.
- For code navigation, search by register base name such as `RLC_RLCS_GPM_STAT`, then inspect call sites for actual read/write semantics.
- When validating usage, check that code shifts values by `*_SHIFT`, masks with `*_MASK`, and preserves unrelated bits during read-modify-write operations.
- Power/clock and boot/IMU sections are especially sequencing-sensitive; look for polling on `ACK`, `BUSY`, `BOOTLOAD_COMPLETE`, and interrupt pending/clear bits in implementation files.

### Chunk 10: `chunk-bf547969d975-00010-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

Partial view of an AMD GPU GC 12.0.0 register bitfield mask header. This chunk defines C preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. It contains no functions or data structures; its role is ABI/hardware-facing symbolic access to packed MMIO register fields.

Purpose and integration role: these macros are consumed by AMDGPU driver code that reads, writes, or composes values for GC graphics block registers. They prevent hard-coded bit positions for clock gating, reset, security, debug, shader, SPI/SQ/SX/TA/TD, GRBMH, and IMU-related registers.

Important areas visible:
- Clock/power gating controls: `GFX_ICG_GL2C_CTRL1`, `CHI_CHR_MGCG_OVERRIDE`, `ICG_CHA_CTRL`, `ICG_CHC_CLK_CTRL`, many `*_FGCG_*`, `*_MGCG_*`, and clock override masks.
- PSP/security/protection: `CPG_PSP_DEBUG`, `CPC_PSP_DEBUG`, `GC_EA_CPWD_SECURE_CTRL`, `GC_EA_CPWD_SDP_SECLEVEL_*`, `GRBM_SEC_CNTL`, `RLC_REG_SEC_INT_STATUS`.
- IMU/RLC boot and RAM access: `GFX_IMU_*`, including bootloader address/size, RLC RAM index/data, core reset/stall/debug bits, and GFX reset control.
- GRBMH status/control: `GRBMH_STATUS`, `GRBMH_SOFT_RESET`, `GRBMH_READ_ERROR`, `GRBMH_INVALID_PIPE`, `GRBMH_SYNC`, and fine-grain clock gating target masks.
- Geometry/PA controls: `GE_RATE_CNTL_*`, `GE_SE_CNTL_STATUS`, `PA_CL_ENHANCE`, `PA_*_DEBUG_CNTL`, FIFO depth and busy status fields.
- Shader/SQ controls: `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_CMD`, `SQ_IND_INDEX`, watchpoint registers `SQ_WATCH0..3_*`, DSM/error injection fields, interrupt masks, GL1X status/control.
- SX/SPI debug and resource controls: many `SX_DEBUG_BUSY_*` bit maps, `SPI_DEBUG_*`, CU mask registers, wave lifetime counters/status, trap screen bases, work pending, export/scoreboard buffer sizes.
- Texture pipe start: `TD_CNTL`, `TD_STATUS`, `TD_POWER_CNTL`, `TA_CNTL`, and partial `TA_CNTL_AUX`.

Dependencies: only the C preprocessor and downstream register access helpers are implied. The chunk itself does not include headers or depend on types. Masks use `L` suffix constants, so consumers should treat these as long integer literals but typically combine them into 32-bit register values.

Risks:
- This is hardware contract data; incorrect mask or shift values can corrupt register programming, reset the wrong unit, disable clocking, or mis-handle security/debug controls.
- Several fields cover reserved or full-register masks such as `0xFFFFFFFFL`; writes must preserve reserved bits unless hardware documentation says otherwise.
- Security/debug override fields like `SECURE_REG_OVERRIDE`, `GPA_OVERRIDE`, `DEBUG_ENABLE`, error injection, and trap/watch controls are sensitive and should not be casually enabled.
- The chunk begins and ends mid-file, so register address definitions, include guards, neighboring fields, and helper macros are not visible here.

Study notes: read each register block by `// addressBlock` comments, then map related `__SHIFT` and `_MASK` pairs. The visible naming is highly regular, so downstream code likely uses generic macros to set fields by `(value << SHIFT) & MASK`. For debugging GPU hangs, the most relevant visible status families are `GRBMH_STATUS`, `SPI_DEBUG_BUSY`, `SX_DEBUG_BUSY_*`, `SQG_STATUS`, `TD_STATUS`, and PA/SU/CL busy bits.

### Chunk 11: `chunk-bf547969d975-00011-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

Partial chunk of an AMDGPU GC 12.0.0 ASIC register bitfield header. It contains C preprocessor constants for register field shifts and masks, grouped by hardware `addressBlock` comments. There is no executable logic here; the file is ABI/binary-tooling-relevant because these constants define how driver code encodes and decodes GPU register values.

Purpose:
- Provides `__SHIFT` and `__MASK` macros for packed 32-bit GPU registers.
- Supports register programming, diagnostics, debug controls, shader setup, cache/TLB controls, RAS signatures, and render backend/depth buffer configuration.
- Values are hardware-contract constants; correctness depends on matching the GC 12.0.0 register spec.

Important visible areas:
- Texture address/control tail: `TA_CNTL_AUX`, `TA_CNTL2`, `TA_STATUS`, `TA_SCRATCH`.
- Render backend/depth block: `DB_DEBUG*`, `DB_CREDIT_LIMIT`, `DB_WATERMARKS`, `DB_FIFO_DEPTH*`, `DB_RENDER_CONTROL`, `DB_RENDER_OVERRIDE*`, `DB_Z_INFO`, `DB_STENCIL_INFO`, base address registers, depth bounds, count/control, shader/depth interaction.
- Color backend/global backend config: `CB_HW_CONTROL*`, `CB_HW_MEM_ARBITER_CTL`, `CB_CACHE_EVICT_POINTS`, `GB_ADDR_CONFIG*`, `GB_BACKEND_MAP`, `CC_RB_BACKEND_DISABLE`.
- SPI/shader programming: `SPI_SHADER_PGM_*_{PS,GS,HS,ES,LS}`, `SPI_SHADER_USER_DATA_*`, `SPI_SHADER_REQ_CTRL_*`, meshlet config, queue/debug/context-save controls.
- RMI/UTCL1 memory interface and translation controls: `RMI_GENERAL_*`, `RMI_UTCL1_*`, `UTCL1_CTRL_1`, `UTCL1_HASH_CTRL`, status/probe/scoreboard/xbar controls.
- TCP watchpoints: `TCP_WATCH{0..3}_ADDR_{H,L}` and `TCP_WATCH{0..3}_CNTL`.
- RAS signature capture: `RAS_SIGNATURE_*`, `RAS_*_SIGNATURE*`.

Dependencies and usage pattern:
- These macros depend only on the C preprocessor.
- Expected consumers are low-level AMDGPU driver code and register access helpers that combine fields with shifts/masks.
- Naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the low bit, `REGISTER__FIELD_MASK` gives the bit mask.
- Many masks are full-width `0xFFFFFFFFL`, indicating raw 32-bit payload fields such as shader user data, base addresses, checksums, scratch, and signatures.

Integration role:
- Acts as the field-layout companion to register-address headers.
- Driver code can write fields by masking and shifting without hardcoding magic bit positions.
- The chunk covers several pipeline domains: texture/addressing, render backend, shader processor input, memory interface, cache/TLB, RAS, and debug/performance controls.

Risks:
- A wrong mask or shift can silently program the wrong hardware field, causing rendering corruption, hangs, invalid memory behavior, or broken debug/perf features.
- Reserved fields are exposed as macros in multiple registers; callers must know whether writing them is valid for the target ASIC.
- Several fields control cache/TLB invalidation, VMID behavior, XNACK, fault handling, compression, and shader resource state, so misuse can affect correctness and isolation.
- Full-width data macros provide no type safety or range checking.
- The visible chunk starts and ends mid-file, so include guards, address definitions, helper macros, and later field definitions are not visible here.

Study notes:
- Treat this as generated hardware interface data, not handwritten business logic.
- When reading call sites, map register writes back to these macros to understand which hardware field is being changed.
- Pay special attention to paired address low/high fields like `SPI_SHADER_PGM_LO_*`/`HI_*` and `DB_*_BASE`/`*_BASE_HI`; masks show address granularity and high-bit width.
- For shader stages, compare `PS`, `GS`, and `HS` resource macros: they share common concepts such as `VGPRS`, `SGPRS`, `FLOAT_MODE`, `SCRATCH_EN`, `USER_SGPR`, `EXCP_EN`, and `SHARED_VGPR_CNT`, but bit placements and stage-specific fields differ.
- For debugging GPU hangs, visible status/control families of interest include `TA_STATUS`, `DB_DEBUG*`, `RMI_GENERAL_STATUS`, `RMI_SCOREBOARD_STATUS*`, `UTCL1_STATUS`, and `SPI_COMPUTE_WF_CTX_SAVE`.

### Chunk 12: `chunk-bf547969d975-00012-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU GC 12.0.0 register bitfield header. It defines `#define` constants for register field shifts and masks, not executable logic. Consumers use these macros to pack, unpack, or update 32-bit MMIO/register values for depth/stencil, viewport/scissor, rasterization, VRS, shader interpolation/input, scratch/ring, and color blend state.

Important symbol groups visible:

- Depth/stencil: `DB_DEPTH_CONTROL`, `DB_STENCIL_CONTROL`, `DB_EQAA`, `DB_ALPHA_TO_MASK`, stencil ref/op/read/write masks.
- Scissor/viewport/raster state: `PA_SC_VPORT_*_TL/BR`, `PA_SC_SCREEN_SCISSOR_*`, `PA_SC_WINDOW_*`, `PA_SC_CLIPRECT_*`, `PA_SC_EDGERULE`, `PA_SC_RASTER_CONFIG`, `PA_SC_RASTER_CONFIG_1`.
- VRS: `PA_SC_VRS_OVERRIDE_CNTL`, `PA_SC_VRS_RATE_*`, `PA_SC_VRS_RATE_FEEDBACK_*`, `PA_SC_VRS_INFO`.
- Shader/position/color export and interpolation: `SPI_PS_IN_CONTROL`, `SPI_INTERP_CONTROL_0`, `SPI_SHADER_*_FORMAT`, `SPI_BARYC_CNTL`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`.
- Blend/color backend: `CB_RMI_GL2_CACHE_CONTROL`, `CB_BLEND_*`, `SX_PS_DOWNCONVERT*`, `SX_BLEND_OPT_*`, `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`.
- Address/data registers: base-address low/high pairs such as `TA_BC_BASE_ADDR(_HI)`, `PA_SC_VRS_RATE_BASE(_EXT)`, `SPI_GFX_SCRATCH_BASE_LO/HI`, mostly using full-width `DATA_REGISTER` or `BASE_256B` masks.

The dependency model is purely preprocessor-based: C/C++ source includes this header and combines `*_SHIFT` and `*_MASK` constants with register write helpers elsewhere. There are no local type definitions, functions, includes, or validation helpers in this chunk. Macro naming follows the AMD convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Integration role is ABI/hardware-facing: these constants encode GC 12.0.0 register layout and must match hardware specification exactly. Many repeated indexed groups expose hardware arrays, notably 16 viewport/scissor slots, 16 viewport transform/depth slots, 32 pixel-shader input control slots, and 8 MRT/blend slots.

Risks and gotchas:

- This file is highly sensitive to bit accuracy; a one-bit mask or shift error can corrupt unrelated register fields.
- Several full-width masks use `0xFFFFFFFFL`; callers must handle signedness/width carefully on platforms where `long` size differs.
- Reserved fields are exposed in some registers, such as `DB_DEPTH_CONTROL__RESERVED_FIELD_30_MASK`; writing them blindly may be unsafe unless required by hardware guidance.
- Repeated macro blocks invite copy/paste or generation errors. `SPI_PS_INPUT_CNTL_20` onward visibly omit point-sprite texture fields present in `0` through `19`, which may be intentional but should be verified against the register spec before use.
- The chunk ends mid-definition at `PA_CL_POINT_CULL_RAD__DATA_REGISTER__SHIFT`, so this is an incomplete view of the file.

Study notes: read this header as a register schema, not driver behavior. To understand actual behavior, find call sites that use these macros with register names from the matching GC 12.0.0 offset header. Pay special attention to indexed register families and low/high address pairs, since those usually correspond to command stream programming sequences.

### Chunk 13: `chunk-bf547969d975-00013-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 12.0.0. It defines `#define` constants for register field shifts and masks, with names following `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible portion covers graphics pipeline state around clipping, viewport transform, primitive/raster setup, scan converter/binning, MSAA sample locations, color buffer targets, HiZ/HiS/VRS surfaces, and PA/SC/PH tuning/debug controls.

Important symbol groups include `PA_CL_*` clipping and viewport controls, `PA_SU_*` setup/raster state, `PA_SC_*` scan converter and binning controls, `CB_COLOR[0-7]_*` render target metadata, `CB_TARGET_MASK`/`CB_SHADER_MASK`, `DB_HTILE_SURFACE`, and `GE_*`/`VGT_*` geometry controls. Many repeated register families encode per-target color state: base address, view slice range, mip level, attributes, FDCC compression, dimensions, format/number type/component swap, and memory temporal behavior. The visible tail begins `SQ_RUNTIME_CONFIG`, but the chunk cuts off before its full mask definition.

Dependencies are implicit C preprocessor consumers in AMDGPU kernel code or generated register access helpers. This file itself has no includes, functions, types, or executable logic in the visible chunk; it is pure ABI/hardware-definition data. The `L` suffix on masks makes constants long integer literals, which matters for C expression typing when composing 32-bit register values.

Integration role: these masks/shifts are used to construct or decode MMIO/register packet values consistently with AMD GC 12.0.0 hardware. The pairing of every field’s shift with its mask enables call sites to pack values with shifts and clear/set specific fields without hardcoding bit positions.

Risks are mostly correctness and synchronization risks. A wrong mask or shift silently programs hardware incorrectly, potentially affecting rendering correctness, synchronization, cache flush behavior, compression, binning, VRS, or debug/performance features. Reserved fields are present and named in several registers; consumers should avoid writing undocumented values unless matching hardware guidance. The chunk starts mid-file and ends mid-definition, so include guards, register address definitions, generation source, and neighboring context are not visible.

Study notes: treat this as hardware ABI, not ordinary configuration. Patterns are highly regular: single-bit fields have mask `1 << shift`, multi-bit fields occupy contiguous masks, and per-target/per-sample blocks repeat with numeric suffixes. For compiler or binary-tooling study, this file is useful as a dense example of preprocessor symbol tables that encode structured bitfields without C structs.

### Chunk 14: `chunk-bf547969d975-00014-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

This chunk is part of an AMDGPU GC 12.0.0 register bitfield mask header. It defines C preprocessor constants for register field shifts and masks, using the consistent naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible content is data-only: no functions, types, includes, or executable logic appear in this chunk.

Important symbol groups include shader/SQ debug and trap state (`SQ_DEBUG_STS_GLOBAL`, `SQ_DEBUG`, `SQ_SHADER_TBA_*`, `SQ_SHADER_TMA_*`), SPI debug/resource controls (`SPI_CDBG_*`, `SPI_GDBG_*`, `SPI_RESOURCE_RESERVE_CU_*`, `SPI_CONFIG_CNTL*`), UTCL1 virtual memory/cache controls (`UTCL1_CTRL_*`, `UTCL1_IDENTITY_MODE0..7`), TCP texture/cache controls (`TCP_INVALIDATE`, `TCP_STATUS`, `TCP_CNTL*`, `TCP_COMPRESSION_CNTL`), graphics ring and raster/trap registers (`VGT_*`, `GE_*`, `PA_SC_*`, `PA_SU_*`), GL1/GL1X cache and UTCL0 controls (`GL1*_CTRL`, `GL1*_STATUS`, `GL1*_COMPRESSION_MODE`, `GL1*C_UTCL0_*`), SE CAC/DIDT power/throttling controls (`SE_CAC_*`, `DIDT_EDC_*`), and many performance counter low/high data registers (`*_PERFCOUNTER*_LO/HI`).

The file’s integration role is to provide exact hardware ABI constants for other AMDGPU driver code that reads, writes, or composes MMIO register values. Companion address headers likely provide register offsets, while this mask header provides field layout. Callers are expected to combine these constants with bit operations or helper macros to set fields, poll status bits, invalidate caches, configure throttling, reserve shader resources, or read counters.

Dependencies are implicit rather than textual in this chunk: the constants depend on the GC 12.0.0 hardware register specification and on driver code preserving the same macro naming convention. The `L` suffix on masks makes these long integer constants; most masks are 32-bit fields, with full-width masks such as `0xFFFFFFFFL`.

Risks are mostly ABI and maintainability risks. A single incorrect shift or mask can silently program the wrong hardware bit, causing hangs, incorrect cache behavior, broken VM fault handling, bad performance counter reads, or power/throttling misconfiguration. Repeated register families such as `UTCL1_IDENTITY_MODE0..7`, `SPI_RESOURCE_RESERVE_CU_0..15`, and `GL1`/`GL1X` increase copy/paste risk. Several masks cover reserved bits, so driver code should avoid writing arbitrary values unless the corresponding hardware programming guide requires it. The provided chunk starts and ends mid-file, with the final line truncated at `#defi`, so completeness cannot be assessed from this view.

Study notes: read these definitions as a packed 32-bit register map. For any field value, mask width can be inferred from `MASK >> SHIFT`; do not assume enumerated meanings from names alone. Status registers expose busy, fault, retry, stall, and counter state, while control registers expose cache, arbitration, throttling, compression, and resource allocation knobs. When tracing real use, search for the register base name without `__FIELD` first, then inspect how callers pair address macros with these masks.

### Chunk 15: `chunk-bf547969d975-00015-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 12.0.0 shader/graphics blocks. It contains only C preprocessor macros defining bit shifts and masks for register fields; there are no functions, structs, includes, or executable logic visible.

Important symbol groups:

- Performance counter readout registers: `*_PERFCOUNTER{0..n}_{LO,HI}` expose full 32-bit low/high counter fields using shift `0x0` and mask `0xFFFFFFFFL`.
- Performance counter selector registers: many blocks use the recurring layout:
  - `PERF_SEL` / `PERF_SEL0` at bits `[9:0]`
  - optional `PERF_SEL1` at `[19:10]`
  - `CNTR_MODE` around `[23:20]`
  - `PERF_MODE*` in upper nibbles
  - visible blocks include `GE2_SE`, `PA_SU`, `PA_SC`, `SPI`, `PC`, `SQ`, `SQG`, `SX`, `TA`, `TD`, `TCP`, `GL1C`, `GL1XC`, `CB`, `DB`, `RMI`, `PA_PH`, `UTCL1`, `GL1A`, and `GL1XA`.
- Perfmon control registers:
  - `GRBMH_CP_PERFMON_CNTL` and `CP_PERFMON_CNTL_1` define `PERFMON_STATE`, `SPM_PERFMON_STATE`, enable mode, and sample-enable fields.
  - `SQ_PERFCOUNTER_CTRL` / `SQG_PERFCOUNTER_CTRL` gate shader-stage perf collection and disable ME pipe perf paths.
  - `SQ*_PERFCOUNTER_CTRL2` defines `FORCE_EN` and VMID enable masks.
- Thread trace configuration:
  - `SQ_THREAD_TRACE_BUF{0,1}_SIZE`, `BASE_LO`, `BASE_HI` define trace buffer sizing and addressing fields.
  - `SQ_THREAD_TRACE_CTRL`, `MASK`, `TOKEN_MASK`, `WPTR`, `STATUS`, and `STATUS2` define tracing mode, filtering, flush behavior, token inclusion/exclusion, buffer write pointer, completion/error/busy bits, and buffer issue status.
- Filtering:
  - `TCP_PERFCOUNTER_FILTER`, `TCP_PERFCOUNTER_FILTER2`, and `TCP_PERFCOUNTER_FILTER_EN` define fields for buffer/flat/dim/data-format/compression/format/sample/opcode/scope/request-mode filters.
  - `CB_PERFCOUNTER_FILTER` filters color-buffer events by operation, format, clear, MRT, sample count, and fragment count.
- Power/clock gating block starts at `gc_gfx_se_gfx_se_pwrdec`:
  - `GFX_ICG_*`, `CGTT_*`, `SQ_*_CLK_CTRL`, `ICG_*` macros define clock-gating overrides, hysteresis/on-delay fields, perf/debug enables, register overrides, and per-subblock force-on controls.

Dependencies and integration role: these macros are meant to be consumed by AMDGPU driver code that programs MMIO registers through generated register address headers and register access helpers. This file supplies field encoding constants, while actual register addresses and read/write helpers are not visible in the chunk.

Risks:

- The chunk begins mid-token (`ne TCP_PERFCOUNTER2_LO...`), so the first visible line is incomplete and should not be treated as valid standalone source.
- These constants are ABI/hardware-contract sensitive. A wrong shift or mask can silently program the wrong register bits, causing incorrect perf data, broken tracing, hangs, or power-management issues.
- Several register families have similar but not identical layouts; for example `SQ` perf selectors use a `0x000001FFL` `PERF_SEL_MASK`, while many other blocks use `0x000003FFL`. Copying layouts between blocks is unsafe.
- Some `*_SELECT1` layouts differ in naming/order of `PERF_MODE2` and `PERF_MODE3`; consumers must use the exact macro for the target register.

Study notes: treat this as generated hardware metadata, not hand-authored logic. The useful reading pattern is by address block and register family: first identify the hardware block, then the selector/control/filter/status register, then pair each `__SHIFT` with its matching `__MASK` when constructing field values.

### Chunk 16: `chunk-bf547969d975-00016-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

Partial chunk of a generated AMD GPU GC 12.0.0 register bitfield-mask header. It defines C preprocessor constants for register field shifts and masks, using the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

Purpose: provide symbolic bit positions and masks for low-level graphics-core register programming, avoiding hard-coded bit arithmetic at call sites.

Important visible register groups:

- `GFX_ICG_*`, `CGTT_*`, `ICG_*`: clock-gating and clock override controls for SX, TA, TD, CB, RMI, PH, TCP, LDS, SC, GL1/GL1X, and related blocks.
- `GC_USER_*`, `GRBMH_*`: shader array/WGP/RB disable, remap, redundancy, and shader-rate configuration fields.
- `GC_CAC_*`: CAC block/signal selection, thresholds, and many 32-bit accumulator fields for CP, EA, UTCL2, GE, PMM, SDMA, CHC, RLC, GRBM, GL2C.
- `*_STALL_*_LUT_*`, `FIXED_PATTERN_PERF_COUNTER_*`, `HW_LUT_UPDATE_STATUS_*`: LUT pattern fields, fixed performance counters, and hardware LUT update status/error fields.
- `RTAVFS_REG*`: RTAVFS control/status fields for zones, CPO start/stop/ripple counts, voltage/frequency values, PI controller parameters, PSM measurement controls, debug bus controls, and AVFS enable/status.

Dependencies are minimal: this chunk contains only `#define`s and comments, with no includes, types, functions, or generated helper macros visible. Consumers are expected to combine these constants with register read/write helpers elsewhere.

Integration role: this is ABI/binary-tooling-relevant hardware description data. The exact numeric masks and shifts define how driver code encodes and decodes MMIO register values for GC 12.0.0 ASICs. Any mismatch with hardware spec can produce incorrect clock gating, shader/RB remapping, power management, telemetry, or security behavior.

Risks and caveats:

- The chunk starts mid-file with a dangling-looking `0000000L`, so earlier context is unavailable.
- The chunk ends mid-definition at `RTAVFS_REG188__RTAVFSRTAVFSDBGSTREAMFSMBITSEL_MASK`, so the final mask value is not visible here.
- Many fields are reserved or unnamed soft overrides; changing them without hardware documentation is high risk.
- Several masks use full-width values such as `0xFFFFFFFFL`; callers must treat them as unsigned 32-bit register fields despite the `L` suffix.
- Repeated register families are easy to confuse: `GL1` vs `GL1X`, `SA0` vs `SA1`, stall override vs clock override, and CPO start/stop vs ripple count registers.

Study notes:

- Read each block comment, such as `// addressBlock: ...`, as the hardware register namespace boundary.
- For bitfield extraction, use `(value & MASK) >> SHIFT`; for insertion, shift before masking.
- The repetitive RTAVFS section is structured: early registers configure zones and voltage/frequency behavior, middle ranges enumerate CPO start/stop counts, later ranges expose CPO ripple counts and overrides.
- This file is likely generated from hardware register metadata; manual edits should be avoided unless regenerating from the authoritative source.

### Chunk 17: `chunk-bf547969d975-00017-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`

Partial view of a generated-style AMD GPU register bitfield mask header for GC 12.0.0. This chunk defines C preprocessor constants for register field shifts and masks; there are no functions, types, control flow, or runtime logic visible.

Purpose: provide symbolic bit positions and masks for hardware register fields. Consumers can extract or compose register values using paired `__SHIFT` and `_MASK` macros.

Important symbol groups:
- `RTAVFS_REG189` through `RTAVFS_REG194`: RTAVFS voltage/FSM/control/status fields, including voltage code sources, VDD state flags, stop/debug controls, AVFS CPO counts, FSM state, and ripple counter readout.
- `PACKER_CONTROL`: 64-bit-looking debug/packer control fields such as `PackerPresent`, `PackerEnable`, `StreamID`, and reserved ranges.
- `SQ_*`: shader queue / wavefront debug state fields, including wave activity, wave mode/status, private state, GPR/LDS allocation, instruction-buffer counters, exception flags, trap controls, scratch base, hardware IDs, scheduler mode, shader cycle counters, PC, TTMP registers, `M0`, and `EXEC`.
- `SE_CAC_ID` and `SE_CAC_CNTL`: shader engine CAC block/signal selection and threshold fields.

Dependencies and integration role:
- This is intended for inclusion by C source or other headers in the AMD DRM GPU driver tree.
- The macros are ABI/binary-tooling-relevant because they encode hardware register layouts exactly. Any register read/write helper using these constants depends on their bit positions matching the GPU specification.
- The visible file ends with `#endif`, implying it belongs to a larger guarded header, but the guard name and includes are outside this chunk.

Risks:
- Mask/shift mismatches would silently corrupt hardware programming or debug interpretation.
- Reserved fields such as `RESERVED_MASK`, `Rsvd_3_2`, and `Rsvd_63_8` should generally be preserved or written according to hardware rules; this header only names them.
- `PACKER_CONTROL` uses masks wider than 32 bits, while many other registers are 32-bit. Call sites must use an integer type wide enough for `0xFFFFFFFFFFFFFF00L`.
- Macro names are mechanically precise; even apparent spelling oddities like `RTAVFSSTOPATTARGETVOLATGEREADY` should be treated as hardware/header contract names unless verified elsewhere.

Study notes:
- Read these definitions as register layout data: `value = (reg & FIELD_MASK) >> FIELD_SHIFT`.
- Repeated `DATA_MASK 0xFFFFFFFFL` definitions for `SQ_WAVE_TTMP*`, `SQ_WAVE_PC_LO`, `EXEC_*`, etc. indicate full-register payload fields.
- The `SQ_WAVE_STATUS`, `SQ_WAVE_STATE_PRIV`, and exception/trap macros are the most useful areas for understanding wavefront debug and trap state encoding in this chunk.
