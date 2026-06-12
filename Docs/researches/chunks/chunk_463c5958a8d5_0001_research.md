# Chunk Research: chunk_463c5958a8d5_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`
Line range: 1-2473

## Scope

This chunk is the opening portion of the AMD GC 9.4.2 register-offset header. It contains the license, include guard, and a generated-style list of preprocessor constants for graphics/compute hardware register offsets. There are no C functions, types, variables, or executable branches in this range; the public API is entirely macro constants consumed by AMDGPU register-access helpers and ASIC-specific driver code.

## Exported API Surface

The header guard is `_gc_9_4_2_OFFSET_HEADER`. The exported symbols follow two main forms:

- `ix*` indirect-register offsets, visible in this chunk for the DIDT indirect block, for example `ixDIDT_SQ_CTRL0`, `ixDIDT_DB_CTRL0`, `ixDIDT_TD_CTRL0`, and `ixDIDT_TCP_CTRL0`.
- `reg*` MMIO register offsets, usually paired with `reg*_BASE_IDX`. The offset macro is the register offset within an address block, while the `_BASE_IDX` macro selects the base entry in `adev->reg_offset[GC_HWIP][instance][base_idx]` style addressing.

The address blocks covered in this chunk are:

- `didtind`, base `0x0`: DIDT/PCC power-throttling indirect offsets for SQ, DB, TD, TCP, and DBR stall, EDC, threshold, weight, and performance-counter controls.
- `gc_cpdec`, base `0x8200`: command-processor decode/status offsets, including CPC/CPF status, busy/stall counters, ME/MEC control, scratch access, ring read pointers, queue thresholds, ROQ/STQ/MEQ state, and privilege-violation address registers.
- `gc_cppdec`, base `0xc080`: command processor front-end, ring, interrupt, VMID, ECC, UTCL1, pipe priority, firmware program-counter start, interrupt-routine start, context, PQ, and CPC instruction-cache controls.
- `gc_cppdec2`, base `0xc600`: scheduler doorbell controls, EDC counters, DSM controls, GFX MQD base/control, RB status, UTCL1 status, and soft-reset/CPC GFX control registers.
- `gc_cpphqddec`, base `0xc800`: HQD/MQD queue state for compute/GFX queues, including PQ/IB/EOP base and pointer registers, doorbell control, dequeue/offload controls, semaphore/message/atomic controls, context-save state, and AQL/PQ write pointers.
- `gc_didtdec`, base `0xca00`: DIDT indirect index/data access and auto-increment enable.
- `gc_ea_gceadec`, base `0xa800`: GCEA DRAM and IO client/group/VC mapping, priority/urgency/quantum controls, address normalization, address decode bank/config/masks/selectors for multiple address-decode instances, latency sampling, and performance counter registers.
- `gc_ea_gceadec2`, base `0x9c00`: GCEA performance result control, EDC counters, DSM controls, TCC crossbar credits, probe controls, error status, DRAM bank arbitration, and address-decode selection.
- `gc_ea_pwrdec`, base `0x3c000`: `regGCEA_CGTT_CLK_CTRL`, the one visible power/clock-control offset in this chunk, using base index `1`.
- `gc_gccacdec`, base `0xca10`: GC CAC/DIDT/EDC/throttle controls and CAC/SE indirect index/data registers.
- `gc_gdsdec`, base `0x9700`: GDS configuration, protection-fault, EDC, DSM, and WD/GDS control/status offsets.
- `gc_gdspdec`, base `0xcc00`: GDS per-VMID base/size mappings for VMID0-15, GWS/OA VMID mappings, reset/resource controls, context-switch counters, and graphics/pixel/geometry shader context-switch counter groups.
- `gc_gfxdec0`, base `0x28000`: the beginning of the graphics context register block. This chunk includes DB render/depth/stencil controls, PA scissor/window/viewport state, CB masks/blend state, CP context IDs, VGT draw and streamout controls, SPI pixel shader input controls, PA clip/viewport/UCP controls, SX blend optimization, DB/CB shader/depth/color controls, VGT shader-stage/tessellation/geometry controls, multisample AA sample location/mask controls, and ends at `regCB_COLOR0_ATTRIB2`.

Several aliases intentionally map distinct symbolic names to the same numeric offset, preserving compatibility with different hardware naming conventions. Examples visible here include `regCP_RB0_BASE` and `regCP_RB_BASE` at `0x1040`, `regCP_RB0_CNTL` and `regCP_RB_CNTL` at `0x1041`, `regCP_ECC_DMA_FIRST_OCCURRENCE` and `regCP_ECC_FIRSTOCCURRENCE` at `0x107a`, `regCP_HQD_DMA_OFFLOAD` and `regCP_HQD_OFFLOAD` at `0x125e`, `regCP_HQD_HQ_SCHEDULER0` and `regCP_HQD_HQ_STATUS0` at `0x1265`, and `regCP_PIPEID` and `regCP_RINGID` at `0x00d9`.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control is the include guard. Runtime behavior is indirect: consumers pass these macros to register accessors such as `SOC15_REG_OFFSET(GC, inst, reg)`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_DIDT`, or `WREG32_DIDT`; those helper macros combine the register offset with the selected IP block instance and the associated `_BASE_IDX`.

The conceptual access flow for `reg*` entries is:

1. Driver code names an ASIC register using a `reg*` macro.
2. Accessor macros also refer to the matching `reg*_BASE_IDX`.
3. The AMDGPU register-offset table supplies the base address for that base index.
4. The final MMIO address is base plus this header's offset macro.

For `ix*` DIDT entries, driver code uses DIDT indirect accessors or writes the DIDT/CAC index/data MMIO registers defined later in this same chunk.

## State Model

This header stores no mutable software state. It defines a static address map for hardware state. The state represented by the constants includes command processor queue/ring state, HQD/MQD queue state, DIDT/CAC power and EDC controls, GCEA address and arbitration controls, GDS VMID/resource state, depth/color/viewport/rasterization pipeline state, shader input state, and VGT draw/streamout/tessellation state.

`_BASE_IDX` values are part of the state-addressing contract. Most CP, HQD, GCEA, GDS, CAC, and DIDT MMIO registers in this chunk use base index `0`; the graphics context block `gc_gfxdec0` uses base index `1`; `regGCEA_CGTT_CLK_CTRL` also uses base index `1`. A wrong base index would address a different hardware register even if the offset value is numerically correct.

## Dependencies And Consumers

Direct includes visible in this repository are:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`

The macros are designed to pair with the AMDGPU SOC15 register helper layer and the generated register-mask/default headers for the same ASIC family. Nearby usage confirms this pattern: `gfx_v9_4_2.c` uses `SOC15_REG_OFFSET`, `RREG32_SOC15`, and `WREG32_SOC15` with GC registers, including chunk-visible CAC/DIDT-style controls such as `regGC_THROTTLE_CTRL`, `regGC_THROTTLE_CTRL1`, `regGC_CAC_IND_INDEX`, and `regGC_CAC_IND_DATA`. KFD/Aldebaran code uses `SOC15_REG_OFFSET(GC, 0, ...)` with register names from the same generated register namespace.

This file is not self-sufficient for field-level programming. Bit masks, shifts, and defaults live in companion generated headers such as `gc_9_4_2_sh_mask.h` and default headers, while this file only supplies addresses.

## Risks

- Offset or `_BASE_IDX` drift is high impact. These constants feed direct hardware register reads/writes; an incorrect value can corrupt queue setup, power management, memory addressing, rendering state, or error handling.
- Alias macros are intentional but risky during manual edits. Renaming or deduplicating same-offset entries could break consumers that depend on older or block-specific register names.
- The generated format contains sparse offsets and gaps. Filling perceived holes or assuming contiguous ranges would be incorrect.
- The `gc_gfxdec0` section contains many repeated indexed families, such as viewport scissor/depth, PA_CL viewport transforms, SPI PS input controls, streamout buffers, and AA sample locations. Off-by-one edits in these families are hard to notice in review.
- The chunk mixes multiple address spaces and base indices. Code generation, merge, or review tooling must preserve both the block comments and the `_BASE_IDX` pairs.
- Because this is an include-only macro API, ordinary unit tests are unlikely to catch mistakes. Validation depends on compilation against consumers and hardware/ASIC register tests.

## Unresolved Cross-Chunk References

- This chunk ends in the middle of `gc_gfxdec0`. The next chunk continues the color-buffer register family starting with `regCB_COLOR0_VIEW`, `regCB_COLOR0_INFO`, `regCB_COLOR0_ATTRIB`, DCC/CMASK/FMASK, and later color target instances. Any merged file report should treat `gc_gfxdec0` as spanning this and later chunks.
- Later chunks are expected to define many register names referenced by `gfx_v9_4_2.c`, such as SQ, GRBM, TCP, SPI debug, UTCL2/VML2, and additional CB/DB/PA/VGT/SPI register families not visible or only partially visible here.
- Field masks/shifts and reset defaults are outside this offset header and must be researched from companion generated headers if the merged report needs bit-level behavior.
- The final `#endif` for the include guard is outside this chunk, so full-header syntactic closure must be validated across later chunks.
