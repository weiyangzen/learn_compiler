# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h/chunk-cdf9eeb14523-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h/chunk-cdf9eeb14523-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h/chunk-cdf9eeb14523-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h/chunk-cdf9eeb14523-00004-of-00005_research.md` |
| 5 | 1048576-1164003 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h/chunk-cdf9eeb14523-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-cdf9eeb14523-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 12.0.0. It contains only preprocessor constants: register names mapped to numeric offsets plus companion `_BASE_IDX` constants. The visible portion covers SDMA0/SDMA1, GRBM, CP, PA/VGT/GE, compute shader dispatch registers, RAS, and GC CAC/EDC/throttle registers.

Important symbols are organized by commented `addressBlock` and `base address`. Each register has a `reg...` macro and a `reg..._BASE_IDX` macro. SDMA blocks dominate the chunk: `regSDMA0_*` offsets start at `0x0000`, while `regSDMA1_*` mirror the same layout shifted to `0x0600`. Each SDMA engine exposes queue register groups `QUEUE0` through `QUEUE7`, including ring buffer control/base/read/write pointers, IB state, doorbells, context save addresses, scheduling/preemption, MQD base/control, dequeue, and context status. Nonzero `_BASE_IDX` values appear for some high-address blocks such as SDMA hypervisor, PSP, perf, power, and CAC/EDC registers.

There are no C functions, structs, includes, or runtime logic in this visible chunk. The direct dependency is the C preprocessor and consumers that include this header to build MMIO register access code. The include guard is `_gc_12_0_0_OFFSET_HEADER`. This file likely pairs with separate mask/shift headers, but that is not visible here and should not be assumed for use details beyond the offset constants.

Integration role is ABI/hardware-interface critical: these constants are used by AMD DRM driver code to address GPU registers for command processor, DMA, compute dispatch, power, performance counters, virtualization, error reporting, and queue management. The `_BASE_IDX` value likely selects a register aperture/base table used by accessor macros elsewhere; callers must pass both the offset and the correct base index pattern expected by that accessor.

Notable risks are mechanical correctness and aliasing. Some registers intentionally share offsets under different names, such as `regCP_RB0_RPTR` and `regCP_RB_RPTR`, and compute destination/thread-management names sharing offsets like `regCOMPUTE_DESTINATION_EN_SE0` and `regCOMPUTE_STATIC_THREAD_MGMT_SE0`. Generated headers like this are brittle if hand-edited: a wrong hex offset or base index can silently program the wrong hardware register. The chunk ends mid-definition at `regPWRBRK_STALL_PATTERN_3_4`, so the file is incomplete from this prompt.

Study notes: read by address block first, not alphabetically. For SDMA, recognize the repeated per-queue stride pattern and compare SDMA0 vs SDMA1 offsets when debugging queue setup. For compute, focus on `COMPUTE_PGM_*`, `COMPUTE_DIM_*`, `COMPUTE_USER_DATA_*`, and dispatch/relaunch registers as the main dispatch programming surface. For GPU reset/debug work, the visible GRBM and CP status/error registers are likely central symbols to search for in driver code.

### Chunk 2: `chunk-cdf9eeb14523-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 12.0.0. It contains only preprocessor constants mapping symbolic register names to numeric offsets plus companion `_BASE_IDX` constants used to select the register aperture/base index.

Important visible symbol groups:

- Power/throttle/CAC registers: `regPWRBRK_*`, `regDIDT_*`, `regGC_EDC_*`, `regGC_CAC_WEIGHT_*`, `regGC_CAC_IND_INDEX/DATA`.
- EA/SDP blocks: `regGC_EA_CPWD_*` and `regGC_EA_SE_*` define arbitration, priority, credits, reserves, backdoor credit controls, and enable registers.
- GCVM/GCMC virtual memory blocks: `regGCMC_VM_*`, `regGCVM_L2_*`, `regGCVM_CONTEXT*_CNTL`, invalidation request/ack/semaphore registers, page-table base/start/end address pairs, protection fault status/address/default registers, IOMMU/translation-assist controls.
- CP command processor blocks: `regCP_*`, `regCPC_*`, `regCPF_*`, `regCPG_*`, including ring buffer base/control/read/write pointers, doorbell ranges, interrupts, VMID/preemption, queue/HQD/MQD state, DMA watch registers, soft reset, debug/status, and graphics HQD controls.
- PF/VF and PF-only virtualization-visible controls: `regCP_UNMAPPED_QUEUE0..63`, `regCP_UNMAPPED_DOORBELL`, `regGRBM_GFX_CNTL`, `regCP_DFY_*`, `regGCR_*`.
- User/config graphics command registers: draw/index/dispatch state such as `regVGT_*`, `regGE_*`, `regCP_INDEX_*`, `regCP_DRAW_INDX_INDR_ADDR*`, `regCP_DISPATCH_INDR_ADDR*`.
- MES/RS64 firmware-visible registers: `regCP_MES_*` and start of `regCP_MEC_*`, including program counters, interrupt vectors, machine CSRs, timers, local aperture/scratch mappings, doorbell controls, and data-cache apertures.

Dependencies are implicit: this header provides constants to C code or other headers in the AMDGPU driver that perform MMIO register access. The visible code has no functions, types, includes, or runtime logic. Comments identify hardware `addressBlock` names and base addresses, which are important context for tooling or driver code that groups offsets by hardware block.

Integration role: these macros are ABI/binary-tooling-relevant because incorrect offsets can make the kernel driver read/write the wrong hardware register. `_BASE_IDX` values distinguish register address spaces; visible values are mostly `0` for lower/base blocks and `1` for config/perf/uconfig-style spaces. Several aliases intentionally share offsets, such as `regCP_RB0_BASE`/`regCP_RB_BASE`, `regCP_RINGID`/`regCP_CP_PIPEID`, `regCP_HQD_DMA_OFFLOAD`/`regCP_HQD_OFFLOAD`, and `regCP_MES_INTR_ROUTINE_START`/`regCP_MES_MTVEC_LO`.

Risks: hand-editing is high risk because constants are dense, repetitive, and hardware-specific. Alias collisions may be intentional, so duplicate numeric values are not automatically errors. The chunk begins and ends mid-file, so header guards, includes, earlier/later register ranges, and bitfield definitions are not visible here.

Study notes: read this as a register map, not driver behavior. Track each macro by three facts: symbolic name, numeric offset, and `_BASE_IDX`. For VM work, focus on `GCVM_CONTEXT*`, invalidation, page-table, protection-fault, and IOMMU/translation-assist registers. For scheduling/queue work, focus on `CP_RB*`, `CP_HQD*`, `CP_GFX_HQD*`, `CP_MQD*`, doorbell, and MES/RS64 registers.

### Chunk 3: `chunk-cdf9eeb14523-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`

This chunk is a generated AMD GPU register-offset header for the GC 12.0.0 IP block. It contains only C preprocessor `#define`s mapping symbolic register names to MMIO/register-space offsets, plus matching `*_BASE_IDX` constants that select the register base aperture/index. The visible region is a partial slice of the file, covering CP/MEC/RS64, cache/channel blocks, performance counters, RLC/RLCS, PSP/security-facing registers, IMU registers, and shader-engine registers.

Important symbol families include:

- `regCP_MEC_*`, `regCP_GFX_RS64_*`, `regCP_HYP_*`, `regCP_MES_*`: command processor, MEC/MES, RS64, instruction/data cache, microcode, interrupt, and aperture registers.
- `regGL2C_*`, `regGL2A_*`, `regCH*`: GL2 cache and channel/cache hierarchy controls, status, masks, invalidation, and performance counters.
- `reg*_PERFCOUNTER*_LO/HI`, `reg*_PERFCOUNTER*_SELECT*`, `regRLC_SPM_*`: performance-monitoring counters, selectors, streaming performance monitor ring/accumulator controls.
- `regRLC_*`, `regRLC_RLCS_*`: RLC firmware/control/status, power gating, clock counting, doorbells, semaphores, UTCL error/status, IMU messaging, SRM/GPM memory access, and RLCS decoder range.
- `regGDFLL_*`, `regGRTAVFS_*`, `regRTAVFS_*`, `regXVMIN_*`: voltage/frequency control-related register accessors.
- `regGRBMH_*`, `regPA_*`, `regSQ*`, `regSPI_*`, `regSX_*`: shader-engine, primitive assembly, shader queue, shader processor interpolator, and debug/status controls.
- `regGFX_IMU_*`: graphics IMU messaging, RAM access, bootloader, reset, and core-control registers.
- `regGC_EA_CPWD_SECURE_CTRL`, `regGRBM_SEC_CNTL`, `regRLC_REG_SEC_INT_STATUS`: security/PSP-facing register definitions.

The `addressBlock` comments group registers by hardware decoder block and give base addresses such as `0x33600`, `0x33800`, `0x34000`, `0x36000`, `0x3e000`, `0x3b000`, and shader-engine bases like `0x8180`, `0x8800`, `0x8c00`, `0x9000`. The macro offsets are not raw byte addresses in this visible style; they are register offsets used by AMDGPU register access helpers that combine offset and base index. Most CP/RLC/GC-wide registers use `BASE_IDX 1`, while shader-engine-local blocks use `BASE_IDX 0`.

Dependencies are implicit: driver C code includes this header together with matching shift/mask headers and AMDGPU register access macros. This file does not declare functions, structs, enums, or executable logic. Its integration role is ABI-like within the driver: these names are consumed by low-level initialization, firmware loading, power management, perf monitoring, interrupt handling, debug, and hardware bring-up code.

Risks are typical for generated register maps. A wrong offset or `BASE_IDX` can silently target the wrong hardware register, causing hangs, broken firmware loading, bad performance counter reads, incorrect power-gating behavior, or security/isolation failures. Alias definitions are visible, for example `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR` both map to `0x5814`, and `regRLC_GPM_STAT` aliases `regRLC_RLCS_GPM_STAT`; consumers must know whether aliases are semantic compatibility names or distinct hardware views. The chunk starts and ends mid-file, so include guards, generation metadata, and adjacent register families are not visible here.

Study notes: read these macros as a hardware map, not as normal application configuration. The useful mental model is grouped decoder blocks plus repeated register patterns: `*_LO/HI` for 64-bit addresses/counters, `*_BASE/MASK/CNTL` for apertures, `*_SELECT/SELECT1` for performance event muxing, and `*_ADDR/DATA` pairs for indirect indexed access. For compiler or binary-tooling study, this file is relevant mainly as preprocessor-visible constants that affect compiled MMIO accesses; it has no control flow but strongly determines the binary’s hardware register transactions.

### Chunk 4: `chunk-cdf9eeb14523-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 12.0.0. It contains only preprocessor constants mapping symbolic register names to MMIO/register offsets plus companion `*_BASE_IDX` values. The visible content is organized by `// addressBlock` comments with base addresses, covering graphics shader/export, texture/depth/color, rasterization, cache, RMI/UTCL1, power/CAC, RAS, and performance counter blocks.

Important symbols include large register families such as `regSPI_SHADER_*`, `regDB_*`, `regCB_COLOR*`, `regPA_SC_*`, `regPA_CL_*`, `regSQ_*`, `regTCP_*`, `regGL1*`, `regSE_CAC_*`, and `reg*_PERFCOUNTER*`. Many families are indexed by stage or slot: PS/GS/HS shader program and user-data registers, 16 viewport/scissor sets, 8 color render targets, 16 CU resource reservation registers, and paired low/high performance counters. `*_BASE_IDX` is consistently `0` for early address blocks and `1` for later blocks whose comments show higher base addresses such as `0x28000`, `0x2a500`, `0x30000`, and `0x34000`.

Dependencies are implicit: consumers must include this header and use these macro names with AMDGPU register access helpers elsewhere. This file does not define field masks, structs, functions, enums, or access policy. It depends on exact naming alignment with related generated headers and driver code that reference these `reg...` names.

Its integration role is ABI/binary-tooling-relevant: these constants are the numeric contract between driver code and GC 12.0.0 hardware register layout. Incorrect values can cause writes to the wrong GPU register, affecting rendering state, shader setup, cache behavior, debug/trap handling, RAS reporting, or perf counter collection.

Risks: the chunk starts mid-definition context and ends truncated at `#define regSQG_PERFCOUNTER7_HI`, so completeness cannot be verified from this view. Duplicate aliases are visible, notably `regGB_ADDR_CONFIG` and `regGB_ADDR_CONFIG_1` sharing `0x13de`, which may be intentional but should be treated carefully by tooling. The offset space resets within blocks, for example `gfxdec0` begins at `0x0000` with `BASE_IDX 1`, so consumers must not treat raw macro values as globally comparable without considering `BASE_IDX` and the register access convention.

Study notes: read this as a register map, not executable logic. The addressBlock comments are the main structure. Pair each `regFOO` with its immediate `regFOO_BASE_IDX`. Families with sequential numbering are useful for recognizing arrays that may be programmed in loops elsewhere, but this header itself exposes them as individual macros rather than array metadata.

### Chunk 5: `chunk-cdf9eeb14523-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`

This chunk is the tail of an AMD GPU register-offset header for GC 12.0.0. It contains preprocessor constants mapping hardware register names to numeric offsets, plus matching `_BASE_IDX` constants for MMIO-style `reg*` entries. There is no executable logic here; its role is ABI/hardware-interface definition for driver code that programs or reads GPU blocks.

Important symbols are grouped by visible `addressBlock` comments. The first visible region defines many `*_PERFCOUNTER*_LO/HI` registers for SX, TA, TD, TCP, GL1C/GL1XC, CB, DB, RMI, PA_PH, UTCL1, GL1A/GL1XA. The `gc_gfx_se_gfx_se_perfsdec` block defines performance counter select/control registers such as `regSQ_PERFCOUNTER*_SELECT`, `regSQG_PERFCOUNTER_CTRL`, `regSQ_THREAD_TRACE_*`, and per-block select registers for PA, SPI, PC, SX, TA, TD, TCP, cache, CB, DB, RMI, and UTCL1. Later power/hypervisor/security blocks define clock-gating and user-visible topology controls including `regGFX_ICG_*`, `regCGTT_*`, `regGC_USER_SHADER_ARRAY_CONFIG`, `regGC_USER_RB_BACKEND_DISABLE`, remap controls, and `regUTCL1_SECURITY`.

The `ix*` constants are indirect-register offsets rather than normal `reg*` MMIO offsets. Visible indirect spaces include `cpwd_gccacind` for GC CAC accessors and LUT/status/perf pattern registers, `rtavfs_rtavfs_ind_reg_blk` with sequential `ixRTAVFS_REG0` through `ixRTAVFS_REG194`, `dbgu_gfx_ports_blk` with `ixPACKER_CONTROL`, `gfx_se_sqind` with SQ wave/debug registers, and `gfx_se_secacind` with `ixSE_CAC_ID` and `ixSE_CAC_CNTL`.

Dependencies are purely textual: downstream C/C++ driver code includes this header and uses these macro names with AMD register access helpers. The constants depend on companion headers for bitfield masks/shifts and on access macros that know how to apply `_BASE_IDX` or indirect index spaces; those are not visible in this chunk.

Integration role is low-level and brittle: these definitions are the contract between the DRM AMDGPU driver and GC 12.0.0 hardware register layout. Perf monitoring, SQ thread tracing, clock-gating, shader-array/RB disable configuration, CAC/RTAVFS indirect access, and wave debug tooling can all depend on these exact offsets.

Risks are mostly data correctness risks. A wrong hex value, duplicate alias, missing `_BASE_IDX`, or confusing `reg*` versus `ix*` access path can cause reads/writes to the wrong hardware register. Some names intentionally alias the same offset, for example `regGRBMH_CP_PERFMON_CNTL` and `regCP_PERFMON_CNTL_1` at `0x3808`, or `regGRBMH_GC_USER_SA_UNIT_DISABLE` and `regGC_USER_SA_UNIT_DISABLE_1` at `0x5b92`; consumers must treat aliases as hardware naming variants, not separate registers.

Study notes: read this file as generated hardware metadata, not hand-authored logic. Preserve numeric formatting, ordering, and block comments when comparing versions. For code navigation, search for the macro name used by driver logic rather than trying to infer behavior from this header alone.
