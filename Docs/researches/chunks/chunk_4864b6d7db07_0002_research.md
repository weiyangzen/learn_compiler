# Chunk Research: chunk_4864b6d7db07_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`
Line range: 4617-9229

## Scope

This chunk is a middle slice of the generated GFX 8.1 register field mask/shift header. It contains 4,613 visible `#define` lines, all following the generated convention:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

The range is data-only preprocessor content. It defines no functions, structs, enums, inline helpers, includes, or executable C statements. The first visible register is `CP_HQD_HQ_CONTROL1`, immediately after `CP_HQD_HQ_STATUS1` from the previous chunk. The last visible line is `RLC_ROM_CNTL__EFUSE_DISTRIB_EN_MASK`, so the corresponding shift and the rest of `RLC_ROM_CNTL` continue in the next chunk.

Major register families visible in this chunk include CP HQD queue state, depth buffer (`DB_*`) state, render backend and graphics block (`CC_*`, `GC_USER_*`, `GB_*`) tiling and EDC state, RAS signatures, GRBM status/debug/perf counters, PA clip/setup/scissor/rasterization state, clipper and setup debug state, compute dispatch/program state, CSPRIV tracing, and the beginning of RLC control/perf/debug/BIST/ROM state.

## APIs And Data Defined

The public API surface is the macro set itself. Driver code can include this header and use the symbolic masks and shifts to pack, unpack, update, or test bitfields in MMIO register values. This header supplies field layout only; it does not supply register offsets.

Notable visible API groups:

- `CP_HQD_*`: HQD EOP base/control/read/write pointers, context-save base/control/size, control-stack and wavefront-state offsets, GDS resource state, HQD error fields, and EOP completion counters.
- `DB_*`: depth/stencil buffer base addresses, depth/stencil surface layout, render/depth/stencil control, clear values, HTILE data/surface/preload controls, EQAA/sample-related fields, shader/depth interaction control, counters, debug registers, credits, watermarks, FIFO depths, clock-gating controls, zpass/occlusion counts, and DB perf counters.
- `CC_RB_*`, `GC_USER_RB_*`, `GB_*`: render-backend redundancy/disable maps, graphics address configuration, backend maps, tile-mode entries `GB_TILE_MODE0` through `GB_TILE_MODE31`, macrotile-mode entries `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15`, EDC mode/config, and RAS signature registers.
- `GRBM_*`: CAM mapping, GRBM control/power/status, per-shader-engine status, soft reset, debug select/data/snapshot, gfx indexing and broadcast-write selection, read/write error attribution, interrupt/trap controls, DSM bypass, GRBM/global/per-SE perf counter selects and values, scratch registers, and `GRBM_NOWHERE`.
- `PA_CL_*`: viewport transform scale/offset registers for viewports 0-15, VTE control, VS output control, NaN/Inf handling, clip control, guardband adjustment, six user clip planes, point parameters, clip enhancement, and clip reset debug.
- `PA_SU_*`: setup/raster primitive state including vertex quantization, point/line size, line stipple, primitive filter, culling/polygon mode, polygon offset, screen offset, setup perf counters, and SU debug select/data.
- `PA_SC_*`: AA config/masks/sample locations, centroid priority, clip rectangles, edge rules, line controls, raster config, generic/screen/window/viewport scissor rectangles, viewport Z min/max, SC enhancement/DSM/FIFO state, screen extents, SC perf counters, trap-screen registers, and SC debug select/data.
- `CLIPPER_DEBUG_REG*`, `SXIFCCG_DEBUG_REG*`, `SETUP_DEBUG_REG*`: low-level debug bus fields exposing FIFO fullness/emptiness, valid bits, state-machine state, vertex-store indices, clip codes, event flags, and setup/clipper internal state.
- `COMPUTE_*`: dispatch initiator, dimensions, starts, thread counts, pipeline/perf count enables, program/TBA/TMA addresses, compute program resources, VMID, resource limits, static CU masks per shader engine, temporary ring size, restart coordinates, thread trace, dispatch/threadgroup IDs, relaunch payload, wave restore control/address, and 16 compute user-data registers.
- `CSPRIV_*`: compute private queue connection fields and thread-trace threadgroup/event fields.
- `RLC_*`, `SMU_RLC_RESPONSE`, `GPU_BIST_CONTROL`: RLC control/debug/memory-controller/safe-mode/sleep/status/perf/load-balance/GPM ucode fields, SMU response field, GPU BIST control, and the start of `RLC_ROM_CNTL`.

## Control Flow

There is no direct runtime control flow in this chunk. The macros influence later control flow indirectly through register programming helpers that compose values like:

1. Read or initialize a 32-bit register value.
2. Clear a field with `<REGISTER>__<FIELD>_MASK`.
3. Insert a shifted field value using `<REGISTER>__<FIELD>__SHIFT`.
4. Write the composed value to an MMIO offset from the matching GFX 8.1 offset header.

Any branch, wait loop, reset path, queue setup path, compute dispatch setup, or debug/perf collection path that tests or writes one of these fields depends on the masks and shifts being correct. Status fields such as `GRBM_STATUS__GUI_ACTIVE`, `GRBM_STATUS2__RLC_BUSY`, `DB_*_BUSY/CLEAN`, `RLC_STAT__RLC_BUSY`, and HQD pointer/error fields are particularly likely to feed polling and recovery flows outside this header.

## State And Data Effects

This chunk has no mutable C state and performs no reads or writes by itself. It defines compile-time constants that describe hardware register state layout.

State affected by consumers includes:

- Compute queue and HQD EOP/context-save state.
- Depth/stencil surfaces, HTILE compression metadata, clears, depth/stencil tests, EQAA/MSAA behavior, depth bounds, counters, and DB debug/perf state.
- Tile/macro-tile layout and graphics backend mapping, which are shared assumptions for memory addressing and render-backend routing.
- GRBM global and per-shader-engine busy/clean/error/interrupt/debug/perf state.
- Viewport transform, clipping, culling, setup, rasterization, scissor, AA sample location, centroid, line, and polygon-offset state.
- Low-level clipper/setup/SX debug visibility into internal FIFOs and state machines.
- Compute dispatch dimensions, program address/resource descriptors, CU masks, VMID, user SGPR data, tracing, relaunch, and wave restore state.
- RLC control, safe-mode handshakes, memory-controller transaction attributes, sleep/clock/perf/load-balance/debug/ucode/BIST/ROM controls.

## Dependencies

- This header is the field-layout companion to the GFX 8.1 offset header under the same ASIC register tree. Consumers need both an offset macro and these mask/shift macros to address and modify fields safely.
- Generated AMD GPU register access code typically uses token-pasting helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or local equivalents that expect exact `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` names.
- The register semantics depend on the GFX 8.1 hardware specification or generated register database. This file preserves the numeric contract but does not explain enumerated field values.
- CP/KFD/HQD setup paths, amdgpu GFX initialization, reset/idling code, perf counter code, debugfs/register dump code, compute dispatch setup, RLC firmware/control paths, and graphics pipeline state setup may all reference this macro surface.
- Neighbor chunks define adjacent fields for registers split by the requested boundaries: preceding CP MQD/HQD fields before line 4617 and the remainder of `RLC_ROM_CNTL` and later RLC state after line 9229.

## Risks And Invariants

- The critical invariant is exact mask/shift pairing. A wrong mask, wrong shift, or mismatched field name can compile cleanly but pack a value into the wrong hardware bits.
- Many values use full-width masks such as `0xffffffff`; consumers must still use the matching shift and register offset rather than assuming all full-width `DATA`, `COUNT`, or address fields have identical semantics.
- Several generated names contain doubled `MASK` tokens, for example fields ending in `_MASK_MASK`. These are not typos in this file's naming scheme; token-pasting consumers may rely on the exact generated names.
- Repeated instance arrays must remain regular: `GB_TILE_MODE0..31`, `GB_MACROTILE_MODE0..15`, viewport/scissor/Z arrays for 0-15, AA sample-location grids, per-SE GRBM status/perf selectors, and compute user data 0-15. A copy/paste error in one instance could redirect only that hardware lane or viewport.
- Status/debug/perf fields often expose live hardware state. Incorrect masks in `GRBM_STATUS*`, `DB_DEBUG*`, `CLIPPER_DEBUG_REG*`, `SXIFCCG_DEBUG_REG*`, or `RLC_STAT` could make diagnostics or idle waits misleading.
- Reset and safe-mode fields (`GRBM_SOFT_RESET`, `RLC_SAFE_MODE`, `RLC_RLCV_SAFE_MODE`, `RLC_SMU_SAFE_MODE`) are high risk because a single-bit mistake can affect recovery or firmware handshakes.
- Address and memory attributes in HQD, DB surface bases, compute program/TBA/TMA/wave restore, and RLC memory-controller controls should be treated as hardware ABI fields. Mask changes can cause invalid memory addressing, coherency problems, or security/isolation issues.
- The requested chunk is not a standalone syntactic or semantic unit. It starts after `CP_HQD_HQ_STATUS1` and ends mid-`RLC_ROM_CNTL`, so validators must allow boundary-split registers.

## Unresolved Cross-Chunk References

- Lines before 4617 contain `CP_MQD_CONTROL` and `CP_HQD_HQ_STATUS1`; these establish adjacent CP/HQD context but are outside this chunk.
- The shift for `RLC_ROM_CNTL__EFUSE_DISTRIB_EN_MASK` and the remaining `RLC_ROM_CNTL` fields begin after line 9229.
- The matching offset definitions for all visible registers are outside this file and are required to map these masks to actual MMIO addresses.
- Enumerated meanings for fields such as tile modes, array modes, cache policies, memory types, compare functions, stencil ops, reset commands, safe-mode messages, and perf selector IDs are not defined in this chunk.
- Runtime users of these fields are outside the chunk, so this report cannot confirm which fields are actively used by the local driver, firmware loading, KFD queue setup, debug/perf tooling, or recovery paths.
