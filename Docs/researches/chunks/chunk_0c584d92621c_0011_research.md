# Chunk Research: chunk_0c584d92621c_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 24667-27060

## Scope

This chunk is a generated-style AMD GC 11.0.3 register bitfield header slice. It contains only C preprocessor `#define` constants for register field shifts and masks. There are no functions, structs, enums, variables, executable statements, or local algorithms in this range.

The visible API is the macro set used by AMDGPU graphics code to pack and unpack fields in GC hardware registers:

- `<REGISTER>__<FIELD>__SHIFT` gives a field's starting bit position.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted register mask.

The chunk starts inside `PA_SU_OVER_RASTERIZATION_CNTL`, after earlier fields for that register were already defined, and ends inside `SQ_SHADER_TMA_HI`, before its mask definitions are visible.

## API Surface

The first part continues graphics pipeline, primitive assembly, rasterization, depth, and shader-stage state fields:

- `PA_*` and `PA_SC_*` rasterizer/scissor/viewport-related controls: stereo controls, VRS combiners, point and line sizing, line stipple, MSAA mode, scan conversion walk control, centroid priority, anti-alias sample locations, sample masks, conservative rasterization, NGG mode control, binner controls, and shader-control wave-break fields.
- `VGT_*` and `GE_*` front-end/geometry/tessellation controls: DMA index format and size fields, primitive ID enable/reset, event initiator fields, draw payload enables, ESGS ring item size, streamout opaque draw fields, GS max output, NGG subgroup control, tessellation distribution, shader stage enables, LS/HS config, tessellation-factor params, and GS instance count.
- `DB_*` depth-buffer fields: HTILE surface layout/metadata settings, stencil-result compare state, preload control, alpha-to-mask, and polygon offset depth-format controls.

The middle of the chunk is dominated by repeated color-buffer target definitions for `CB_COLOR0` through `CB_COLOR7`:

- `CB_COLORn_BASE` and `CB_COLORn_DCC_BASE` expose 32-bit low address chunks in 256-byte units.
- `CB_COLORn_BASE_EXT` and `CB_COLORn_DCC_BASE_EXT` expose 8-bit high address extensions.
- `CB_COLORn_VIEW` describes slice start/max and mip level.
- `CB_COLORn_INFO` describes format, number type, component swap, blend behavior, rounding, and blend optimization flags.
- `CB_COLORn_ATTRIB`, `CB_COLORn_ATTRIB2`, and `CB_COLORn_ATTRIB3` describe fragment count, FMASK/color-fetch constraints, mip0 width/height/depth, max mip, metadata layout, color swizzle mode, resource type, and DCC pipe alignment.
- `CB_COLORn_FDCC_CONTROL` exposes DCC/FDCC compression controls, block sizing, color transform, independent block flags, constant encode controls, low-compression-ratio skip, and compression disable flags.

The later address-block sections add privileged/virtual-function register views:

- `gc_pfvf_cpdec`: `CONFIG_RESERVED_REG0/1`, `CP_MEC_CNTL`, and `CP_ME_CNTL` for MEC/ME/PFP/CE pipe reset, disable, halt, step, and instruction-cache invalidation bits.
- `gc_pfvf_grbmdec`: `GRBM_GFX_CNTL` for selecting pipe, ME, VMID, queue, and context IDs; `GRBM_NOWHERE` as a full-width sink/data field.
- `gc_pfvf_padec`: PA/SC VRS surface controls, PA_SC enhance/debug/optimization controls, binner overrides and event controls, FIFO sizes, force-EOV counters, performance thresholds, trap-screen hypervisor locks, PA/PH interface sizing, PH enhancement/perf-counter/throttle controls, and additional VRS fine-rate override controls.
- `gc_pfvf_sqdec`: the start of shader-queue state, including runtime config, global SQ debug status, register FIFO levels, shader private/shared memory base/config fields, SQ debug single-step controls, and shader trap base/memory address low/high fields.

Common layouts in this chunk include 1-bit boolean flags, 2-bit event routing fields repeated every two bits, 4-bit packed sample coordinates, 8/16/32-bit data or address fields, and high-bit masks such as `0x80000000L` for control/status bits.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time substitution:

1. AMDGPU GC implementation code includes this generated mask header together with matching register-address headers.
2. Callers build or decode register values by shifting field values with `__SHIFT` and constraining them with `_MASK`.
3. Register access helpers issue MMIO or packet-based register writes/reads elsewhere in the driver.

Hardware sequencing is implied by field names rather than implemented here. Examples include CP/MEC halt, step, reset, and I-cache invalidation bits; VGT event initiator fields; binner event mappings for flushes, perf counters, thread trace, draw done, and pipeline-stat events; color-buffer DCC/FDCC compression controls; and SQ debug/trap address controls. Correct ordering must be supplied by consumer code outside this header.

## State Model

This file owns no C state. It describes bit-level views of hardware-backed state:

- Rasterization and primitive state: over-rasterization, stereo, VRS, point/line, MSAA, sample location, conservative rasterization, centroid, and scan-converter control fields.
- Front-end and shader-stage state: VGT DMA/index/tessellation/NGG/stage-enable fields and geometry/tessellation sizing fields.
- Depth/color target state: DB HTILE, stencil compare, preload, alpha-to-mask, polygon offset, CB render-target address/view/format/compression/metadata attributes for eight color targets.
- Command processor state: CP ME/PFP/CE and MEC pipe reset/disable/halt/step/cache-invalidate controls.
- Global register-bus selection state: GRBM pipe/ME/VMID/queue/context routing.
- PA/SC binner and optimization state: binner mode, PBB controls, out-of-order controls, event routing, FIFO sizing, force-EOV limits, performance thresholds, VRS cache/surface controls, and trap-screen write locks.
- Shader queue state at the chunk tail: SQ busy/debug status, register FIFO levels, scratch/private/shared memory base/config fields, single-instruction debug controls, and shader trap address fields.

The mutable state lives in hardware registers. These macros provide constant field encodings for downstream code that mutates or observes that hardware state.

## Dependencies

Direct dependencies are limited to the C preprocessor. The macros are useful only when paired with the matching GC 11.0.3 register-offset definitions, typically in sibling `*_offset.h` or generated ASIC register headers. Downstream AMDGPU code depends on the exact macro names and bit encodings matching the ASIC register database.

The chunk also depends conceptually on hardware documentation for field semantics. This header gives bit positions and masks, but it does not define legal enum values, units for fields such as sizes or thresholds, synchronization requirements for event/flush controls, or safe programming sequences for CB/DB/PA/CP/SQ registers.

## Risks

- Boundary incompleteness: the chunk starts after the first `PA_SU_OVER_RASTERIZATION_CNTL` shift definitions and ends before `SQ_SHADER_TMA_HI__ADDR_HI_MASK`, so both boundary registers need neighboring chunks for complete per-register coverage.
- Generated repetition risk: `CB_COLOR0` through `CB_COLOR7` blocks repeat large macro patterns. A single wrong instance number, shift, or mask would be hard to detect by reading only one block and could corrupt render-target programming for a specific MRT slot.
- Address-width composition risk: CB base and DCC base fields are split into 32-bit low `BASE_256B` fields plus 8-bit `_BASE_EXT` fields. Consumers must combine these with matching address-register definitions and ASIC address granularity rules.
- Signedness risk: masks use an `L` suffix, including all-bit and high-bit values like `0xFFFFFFFFL`, `0xFFFF0000L`, and `0x80000000L`; callers should use unsigned register-width types to avoid signed conversion surprises on platforms where `long` treatment matters.
- Sequencing risk: CP halt/reset/step/cache-invalidate, DB/CB cache and compression fields, VGT event initiator fields, binner event routing, SQ debug/trap fields, and VRS flush/cache controls are hardware-sensitive. The macros do not enforce ordering, privilege constraints, or quiescence requirements.
- Reserved/ECO/debug field risk: many `PA_SC_ENHANCE*`, `PA_PH_ENHANCE`, reserved, ECO spare, and debug fields likely encode workaround or bring-up controls. Changing them without ASIC-specific guidance can alter clock gating, performance counters, flush behavior, or pipeline workarounds.
- Naming irregularity risk: `PA_CL_VRS_CNTL__EXPOSE_VRS_PIXELS_MASK__SHIFT` and corresponding `..._MASK_MASK` contain `MASK` in the field name itself. Consumers must use exact generated names rather than deriving names mechanically from human-readable field concepts.

## Unresolved Cross-Chunk References

- The previous chunk must provide the missing beginning of `PA_SU_OVER_RASTERIZATION_CNTL`, including the earlier field shifts before line 24667.
- The next chunk must provide the rest of `SQ_SHADER_TMA_HI` and the subsequent SQ shader/trap/debug register fields.
- Whole-file synthesis should correlate this mask header with the matching GC 11.0.3 offset header so each field macro can be tied to an actual register address.
- Runtime usage and safe sequencing for CP control, GRBM selection, PA/SC binner/VRS controls, CB/DB compression settings, and SQ trap/debug fields must be resolved in AMDGPU source files that consume these macros.
