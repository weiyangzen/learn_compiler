# Chunk Research: chunk_0607878bcba8_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`
Line range: 4985-7448

## Scope And Purpose

This chunk is part of a generated AMD GPU Graphics Core 10.3.0 register-offset header. It contributes preprocessor constants for memory-mapped register offsets and companion base-index constants used by AMDGPU/KFD code when addressing GC hardware blocks. There are no C functions, structs, enums, executable statements, or local include dependencies in this range.

The visible API surface is entirely macro based:

- `mm<REGISTER_NAME>` expands to a numeric register offset.
- `mm<REGISTER_NAME>_BASE_IDX` expands to the register base aperture selector, either `0` or `1` in this chunk.
- Address block comments group related registers and show the hardware block's base address, but the actual macro value is the offset token consumed by register-access helpers elsewhere in the driver.

## Address Block Map

The chunk starts in the middle of the previous address block:

- Lines 4985-5068: tail of `gc_cpphqddec`, base address `0xc800`, covering compute queue HQD/MQD offsets such as `mmCP_HQD_DMA_OFFLOAD`, queue semaphore/message/atomic registers, HQ scheduler/status/control aliases, EOP/context-save registers, AQL and PQ write pointers, DDID counters, and dequeue status. The address-block header is before this chunk at lines 4924-4925.
- Lines 5072-5078: `gc_didtdec`, base address `0xca00`, defining DIDT indirect index/data and auto-increment enable registers.
- Lines 5082-5130: `gc_gccacdec`, base address `0xca10`, defining GC CAC/EDC/throttle/performance and indirect CAC access registers.
- Lines 5134-5166: `gc_tcpdec`, base address `0xca80`, defining TCP watchpoint address/control registers, UTCL0 status, and TCP performance-counter filter registers.
- Lines 5170-5354: `gc_gdspdec`, base address `0xcc00`, defining GDS/GWS/OA VMID allocation, reset, context-switch, and memory-clean offsets.
- Lines 5358-6640: `gc_gfxdec0`, base address `0x28000`, defining a large context-register aperture for DB, PA, SPI, SX, CB, VGT, GE, IA, WD, and related graphics pipeline state.
- Lines 6644-7300: `gc_gfxudec`, base address `0x30000`, defining CP user-config, pipeline stats, scratch, coherency, DMA, command-buffer, indirect draw/dispatch, UMD VGT/GE/WD state, trap/debug, SQC, DB query counters, GDS access/atomic, and SPI remap offsets.
- Lines 7304-7448: start of `gc_cprs64dec`, base address `0x32000`, defining MES control/status, RISC-V-like machine register, timer/cycle, doorbell, debug pointer, and general-purpose register offsets. This block continues after the chunk.

Within lines 4985-7448 there are 1218 non-`BASE_IDX` register macros and 1218 matching `BASE_IDX` macros. The first 178 `BASE_IDX` definitions are `0`; after entry into `gc_gfxdec0`, most visible registers use base index `1`.

## API Surface

The exported names are intended to be included by low-level AMD register programming code, usually together with matching `*_sh_mask.h` headers that define bit positions and masks. The chunk does not define accessor functions; callers are expected to pass these macros to driver register read/write helpers such as `RREG32`, `WREG32`, SOC15-style register-address macros, or generated tables in other files.

Important macro families visible here:

- `CP_HQD_*` and `CP_MQD_*`: compute hardware queue descriptor, memory queue descriptor, queue pointer, EOP, AQL, context-save, GDS-resource, and dequeue state offsets.
- `DIDT_*`, `GC_CAC_*`, `GC_EDC_*`, `GC_THROTTLE_*`: power, current/activity control, error-detection/control, throttling status, and indirect power/performance register access.
- `TCP_*`: texture cache processor watchpoint and performance filtering offsets.
- `GDS_*`, `GWS_*`, `OA_*`: global data share allocations by VMID, ordered-append resources, global wave sync resources, context-switch counters, memory clean, direct read/write, burst, and atomic access offsets.
- `DB_*`, `CB_*`, `PA_*`, `SPI_*`, `SX_*`, `VGT_*`, `GE_*`, `IA_*`, `WD_*`: graphics context state for depth buffer, color buffer render targets, viewport/scissor/clip/rasterizer state, shader input interpolation, blending, tessellation/geometry/streamout, draw dispatch, and input assembler controls.
- `CP_*` in `gc_gfxudec`: command processor counters, scratch registers, append/fence registers, coherency windows, DMA command buffers, indirect draw/dispatch addresses, completion status, metadata base addresses, and sample status.
- `RLC_GPM_*`, `GRBM_GFX_INDEX`, `SQ_THREAD_TRACE_USERDATA_*`, `SQC_CACHES`: runtime, indexing, tracing, and shader cache-related user-config offsets.
- `CP_MES_*`: micro-engine scheduler program counter, interrupt vector/control, scratch/index registers, machine status/cause/address/timer/cycle CSRs, pipe priorities, process quantum, doorbells, and general-purpose registers.

Several names intentionally alias the same numeric offset, for example `mmCP_HQD_DMA_OFFLOAD` and `mmCP_HQD_OFFLOAD` at `0x1fc2`, `mmCP_HQD_HQ_SCHEDULER0` and `mmCP_HQD_HQ_STATUS0` at `0x1fc9`, `mmCP_HQD_HQ_CONTROL0` and `mmCP_HQD_HQ_SCHEDULER1` at `0x1fca`, and `mmCP_MES_INTR_ROUTINE_START` and `mmCP_MES_MTVEC_LO` at `0x2801`. These aliases appear to provide semantic names for the same hardware location depending on firmware or programming context.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. A comment names an address block and base address.
2. Each hardware register receives one offset macro.
3. The immediately following `_BASE_IDX` macro records the base-index selector for the same register.
4. Repeated indexed families, such as VMID allocations, viewport/scissor arrays, SPI input controls, color target slots, pipe counters, and MES general-purpose registers, are listed in numeric order so consumers and generated tooling can infer regular register layouts.

The chunk boundary itself interrupts two declarative sequences: the HQD sequence began before line 4985, and the MES sequence continues after line 7448.

## State And Data Model

This header does not hold mutable software state. It models hardware state by assigning stable symbolic names to MMIO/register offsets. The state represented by the macros includes:

- Compute queue/HQD state: queue activity, offload, semaphores, message types, atomic pre-ops, queue/EOP pointers, context-save areas, DDID tracking, and dequeue status.
- Power/performance state: DIDT indirect registers, GC CAC/EDC thresholds/status/overflow, throttle controls, and performance counters.
- Memory sharing state: per-VMID GDS ranges and sizes, GWS/OA VMID allocation, reset masks, context-switch counters, and GDS memory operations.
- Graphics context state: render target/depth/stencil resources, viewport/scissor arrays, shader input controls, primitive assembly, tessellation, streamout, multisampling, color target slots, compression/DCC metadata, and extended address fields.
- Command processor/user-config state: append/fence/scratch/coherency/DMA/IB command buffer and indirect draw/dispatch registers.
- MES firmware-visible state: control, interrupt, machine CSR-like registers, counters/timers, doorbells, and general-purpose registers.

The `_BASE_IDX` value is part of the addressing state model. Callers must combine the offset and the matching base index consistently; using the right offset with the wrong base index can address the wrong MMIO aperture.

## Dependencies And Integration Points

Direct dependencies in this chunk are limited to the C preprocessor and the surrounding header guard defined earlier in the file. Practical integration dependencies are external:

- AMDGPU register access helpers consume these `mm*` symbols and their `_BASE_IDX` companions.
- Matching generated shift/mask headers are needed to interpret or set individual bitfields of the registers named here.
- ASIC-specific code for GC 10.3.0 depends on these exact numeric offsets matching hardware documentation and firmware expectations.
- Any table-building scripts or generated register databases must preserve alias definitions, sparse address gaps, block comments, and the one-to-one pairing between register macros and `_BASE_IDX` macros.

## Risks

- Generated-header drift: manual edits or regeneration from a mismatched register database could silently corrupt hardware programming because these constants compile as ordinary preprocessor values.
- Alias handling: tools that assume unique offset values may incorrectly flag or collapse intentional aliases such as HQD scheduler/status/control names, append/fence low-part aliases, atomic pre-op aliases, and MES interrupt/vector aliases.
- Boundary truncation: this chunk alone is not enough to reconstruct the full `gc_cpphqddec` or `gc_cprs64dec` blocks because it starts and ends inside active register families.
- Base-index mismatch: most later definitions in this range use `_BASE_IDX 1` while earlier definitions use `0`; consumers that ignore `_BASE_IDX` can produce wrong register addresses.
- Repeated-family off-by-one risk: indexed families such as 16 viewports, 32 SPI PS input controls, 8 color targets, 4 streamout buffers, and MES GP registers are easy to miscount when generating tables or loops.
- Reserved or compatibility names: macros such as `mmDB_RESERVED_REG_*`, `mmUCONFIG_RESERVED_REG*`, and semantically duplicated aliases should not be treated as normal feature registers without hardware documentation.

## Unresolved Cross-Chunk References

- The `gc_cpphqddec` address-block header and earlier HQD/MQD register definitions are before line 4985. The immediately preceding visible sequence includes `mmCP_HQD_DEQUEUE_REQUEST` at line 4984; this chunk starts with its `_BASE_IDX` companion at line 4985.
- The complete meaning of all bitfields is unresolved in this offset header and must be read from matching GC 10.3.0 shift/mask headers and AMDGPU call sites.
- The `gc_cprs64dec` block continues after line 7448 with `mmCP_MES_GP6_LO_BASE_IDX`, `mmCP_MES_GP6_HI`, GP7-GP9 registers, DM index/data, performance count control, and pending interrupt registers.
- The next address block after this chunk is `gc_gusdec` beginning at line 7474, so any merged report should include that continuation when describing the full file's register map.
