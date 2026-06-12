# Chunk Research: chunk_b5046452eb27_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`  
Line range: 30190-32573

## Scope

This chunk is part of the generated AMD GC 12.0.0 register bitfield mask header. It exposes preprocessor constants only: visible fields are represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros. There are no functions, structs, inline helpers, branches, allocations, or runtime storage in this range.

The range starts inside the `PA_CL_CLIP_CNTL` register group: `PA_CL_CLIP_CNTL__UCP_ENA_0__SHIFT` and the group comment are above the chunk, while the rest of the shifts and all masks are visible here. It ends inside `SQ_DEBUG_STS_GLOBAL`: the chunk includes the `BUSY`, `INTERRUPT_BUSY`, and wave-level shifts plus only the `BUSY_MASK`; the remaining masks continue after line 32573.

The chunk contains 2,180 `#define` lines, split evenly except for the end boundary: 1,091 shift macros and 1,089 mask macros.

## API Surface

The public API is a large set of C preprocessor names consumed by AMDGPU GC 12 code. These names are normally paired with register offset macros from companion address headers and with register access helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, MMIO read/write paths, and PM4 packet construction code.

Major visible macro families include:

- Primitive assembly, clipping, setup, and viewport controls: `PA_CL_CLIP_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_SU_SC_MODE_CNTL`, `PA_CL_NANINF_CNTL`, line stipple controls, primitive filtering, `PA_CL_NGG_CNTL`, over-rasterization, stereo, and `PA_CL_VRS_CNTL`.
- Render target and shader color masks: `CB_TARGET_MASK`, `CB_SHADER_MASK`, and `CB_COLOR_CONTROL`.
- Scan converter and raster state: `PA_SC_MODE_CNTL_0`, `PA_SC_MODE_CNTL_1`, line stipple, line control, AA config, vertex control, centroid priority, sample locations, AA masks, NGG mode, conservative rasterization, shader control, and sample properties.
- Color buffer target state for MRT slots 0 through 7: `CB_COLORn_BASE`, `VIEW`, `VIEW2`, `ATTRIB`, `FDCC_CONTROL`, `ATTRIB2`, `ATTRIB3`, `BASE_EXT`, `INFO`, and `CB_MEMn_INFO`.
- Depth/stencil and HiZ/HiS surface state: `DB_HTILE_SURFACE`, stencil-results compare state, `PA_SC_HIZ_INFO`, `PA_SC_HIS_INFO`, base/base-ext/size registers, `PA_SC_HISZ_CONTROL`, and `PA_SC_HISZ_RENDER_OVERRIDE`.
- Primitive binning and scan-converter tuning: `PA_SC_BINNER_OUTPUT_TIMEOUT_CNTL`, dynamic batch limit, binner control registers, binner override/flags, binner event routing, binner perf thresholds, FIFO sizing, packer wave IDs, ATM control, wave table sizing, and forced EOV count limits.
- VRS and surface-cache controls in the `gc_gfx_se_gfx_se_pfvf_padec` address block: `PA_SC_VRS_SURFACE_CNTL`, `PA_SC_VRS_SURFACE_CNTL_1`, `SC_MEM_SCOPE`, plus VRS-related fields in `PA_CL_VS_OUT_CNTL`, `PA_SC_CONSERVATIVE_RASTERIZATION_CNTL`, and `PA_SC_ENHANCE_3`.
- Hardware enhancement/debug knobs: `PA_SC_ENHANCE`, `PA_SC_ENHANCE_1`, `PA_SC_ENHANCE_2`, `PA_SC_ENHANCE_3`, `PA_PH_ENHANCE`, `PA_SC_HIZ_DEBUG`, and `PA_SC_HIS_DEBUG`.
- A transition into the `gc_gfx_se_gfx_se_pfvf_sqdec` address block with `SQ_RUNTIME_CONFIG` and the beginning of `SQ_DEBUG_STS_GLOBAL`.

The naming convention is consistent across the range:

- `REGISTER__FIELD__SHIFT` gives the least-significant bit position for a field.
- `REGISTER__FIELD_MASK` gives the full unshifted bit mask for that field.
- Full-width data/address registers usually expose one field such as `DATA_REGISTER`, `BASE_256B`, `BASE_256B_EXT`, `THRESHOLD`, or `SIZE` with mask `0xFFFFFFFFL` or a near-full register mask.
- Repeated hardware instances use numbered register prefixes, especially `CB_COLOR0` through `CB_COLOR7`, `CB_MEM0` through `CB_MEM7`, and the 16 `PA_SC_AA_SAMPLE_LOCS_PIXEL_*` registers.

## Control Flow

There is no software control flow in this chunk. All behavior is declarative register layout.

Hardware sequencing implied by these fields is external:

- Rasterization state is assembled by outside code that programs clip/cull controls, viewport transform enables, primitive filter choices, polygon offset, sample locations, conservative rasterization, and shader-output selection before draws.
- Color target programming uses the repeated `CB_COLORn_*` groups to set GPU addresses, slices, mip level, fragment count, compression policy, resource type, format, number type, component swap, blending behavior, and temporal memory policy.
- HiZ/HiS and VRS surface programming uses base/base-ext/size registers plus surface-cache controls and flush/sync-disable fields. Correct sequencing depends on cache invalidation, context synchronization, and render backend state outside this header.
- Binning and PBB behavior is controlled by binner modes, event-control fields, timeout counters, batch/context thresholds, and SC enhancement flags. The chunk describes the knobs, not when the driver should alter them.
- SQ state at the end is status-oriented: `SQ_DEBUG_STS_GLOBAL` exposes busy and wave-level status bits that external debug or reset code can poll or decode.

## State and Hardware Meaning

This chunk describes mutable GPU hardware register state, not software-owned state.

Key state categories visible here:

- Clip/viewport/shader-output state: user clip-plane enables, clip disable and kill controls, DirectX clip-space and rasterization-kill flags, viewport scale/offset enables, vertex format selections, clip/cull distance masks, point size/edge/render-target/viewport/kill/line-width/VRS output enables, and VRS rate combiner bypasses.
- Primitive setup and filtering: face culling, polygon mode and offset enables, provoking vertex policy, perspective correction disable, multi-primitive index-buffer enable, small-primitive filtering, NGG subgroup controls, line stipple, over-rasterization, and stereo state.
- Floating-point exceptional-value handling: `PA_CL_NANINF_CNTL` controls NaN/Inf discard, retain, conversion, W reciprocal behavior, clip-distance handling, and negative-zero output.
- Scan conversion and AA state: line stipple state, SC mode bits, line control, AA sample count/coverage controls, vertex quantization controls, centroid priority order, explicit sample locations for pixel quadrants, and AA masks.
- Geometry and payload state: `GE_SE_ENHANCE`, `VGT_REUSE_OFF`, `VGT_DRAW_PAYLOAD_CNTL`, GS max vertex output and instance count, and NGG subgroup count fields.
- Color buffer target state: eight repeated MRT slots expose base address, slice range, mip level, fragment count, compression and FDCC fields, dimensions, swizzle/tile/resource-type fields, base extension, color format/number type/blend settings, and temporal read/write policy.
- HiZ/HiS and VRS surface state: base addresses, sizes, max tags, evict points, prefetch and flush behavior, nonstalling/partial/EOP sync settings, feedback-rate override, memory-scope controls, and debug overrides for depth/stencil summarization behavior.
- PBB/binner state: binning mode, contexts/states per bin, direct override mode, pipe override flag, event routing tables for CP/VGT/SQ/DB/CB/thread-trace/pixel-pipe events, timeout counters, performance thresholds, FIFO sizes, wave in-flight limits, and forced end-of-vector counters.
- Enhancement and debug state: many fields enable or disable out-of-order scan-converter behavior, clock-gating paths, PBB optimizations, reset processing, fast null-primitive and Z-prepass optimizations, VPZ handling, VRS-rate normalization, and HiZ/HiS test/update behavior. Several fields are named `ECO_SPARE`, `RESERVED`, or `RSVD`, indicating generated access to bits whose public semantics may be limited.

## Dependencies

This header chunk has no direct `#include`s or C dependencies, but practical use depends on:

- Companion GC 12.0.0 address/register headers, especially the matching `_d.h` file that maps these field layouts to register offsets.
- AMDGPU register helper macros that expect the exact `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` naming scheme.
- GC 12 driver code that includes this header, including `amdgpu/gfx_v12_0.c`, `amdgpu/soc24.c`, `amdgpu/mes_v12_0.c`, `amdgpu/gfxhub_v12_0.c`, `amdgpu/sdma_v7_0.c`, `amdgpu/imu_v12_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v12.c`, and KFD queue/MQD code.
- Hardware register database semantics for valid enum values in fields such as formats, number types, sw modes, resource types, sample counts, VRS rates, binning modes, force/override modes, cache flush event masks, and debug mux selections.
- Adjacent chunks of this same generated header for complete register groups split by the requested line boundaries.

## Risks

- Boundary incompleteness: `PA_CL_CLIP_CNTL` starts above this chunk, and `SQ_DEBUG_STS_GLOBAL` continues below it. A merged report must restore those full register definitions.
- Generated-header drift is high impact. A one-bit error in these masks or shifts would directly alter hardware programming for rasterization, render targets, cache behavior, depth/stencil summaries, VRS, or shader debug status.
- The header exposes many low-level tuning and debug bits with names like `DISABLE_*`, `FORCE_*`, `RESERVED_*`, `RSVD`, and `ECO_SPARE*`. These should not be treated as self-documenting safe controls; correct values are ASIC- and firmware-dependent.
- Repeated `CB_COLORn_*` layouts are mechanically similar but must stay per-slot exact. Copying a field from the wrong MRT slot or using an old-generation layout can silently program the wrong target.
- Fields controlling compression, format, swizzle, base address extension, size, and resource type interact with memory tiling and surface metadata outside this chunk. Incorrect combinations can cause rendering corruption or GPU faults.
- HiZ/HiS/VRS surface cache controls include flush, sync, prefetch, max-tag, and evict-point settings. Misprogramming can produce stale depth/stencil/VRS data or introduce synchronization hazards.
- Many binner event-control fields pack two-bit event policies for numerous events. Using the wrong field width or forgetting to preserve adjacent fields can change unrelated event handling.
- The masks use `L`-suffixed integer constants. Callers should use unsigned-width-safe operations where needed, especially for `0x80000000L` masks on platforms where signedness assumptions matter.

## Unresolved Cross-Chunk References

- `PA_CL_CLIP_CNTL__UCP_ENA_0__SHIFT` and the `//PA_CL_CLIP_CNTL` group comment are immediately before line 30190. This report only covers the visible remainder of that register group.
- The next lines after 32573 contain `SQ_DEBUG_STS_GLOBAL__INTERRUPT_BUSY_MASK`, `WAVE_LEVEL_SA0_MASK`, and `WAVE_LEVEL_SA1_MASK`, followed by `SQ_DEBUG_STS_GLOBAL2`, `SH_MEM_BASES`, `SH_MEM_CONFIG`, and `SQ_DEBUG`. The SQ debug/status group is therefore incomplete in this chunk.
- Register offsets are not present in this `_sh_mask.h` file; the merged per-file analysis should connect these field definitions to the matching GC 12.0.0 address header.
- Valid enumerated values for formats, number types, compression modes, swizzle modes, sample counts, binning modes, cache event masks, and VRS/HiZ/HiS debug modes are not defined in this chunk.
- Runtime ownership of these registers is not visible here. Some fields may be programmed through PM4 context state, some through privileged MMIO, and some by firmware or reset/clear-state tables in adjacent driver code.
