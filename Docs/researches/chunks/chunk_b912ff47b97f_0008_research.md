# Chunk Research: chunk_b912ff47b97f_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 16936-19513

## Scope

This chunk is a generated AMD GC 9.4.3 register bitfield header fragment. It contains preprocessor macros only: `#define` constants for register field shifts and masks, plus comment markers naming registers and address blocks. There are no C functions, data structures, runtime branches, or executable control flow in this range.

The range includes 2141 `#define` lines and 428 register comment markers. It covers the tail of the preceding TCP register area, all visible `xcd0_gc_gdspdec` and `xcd0_gc_rasdec` definitions in this slice, and the beginning/middle of `xcd0_gc_gfxdec0` graphics/depth/raster state definitions through `SPI_PS_INPUT_CNTL_19`.

## APIs And Provided Macros

The public surface of this chunk is the set of C preprocessor symbols named in the generated register format:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a field within a 32-bit register value.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Consumers are expected to combine these with register offsets from sibling generated headers, especially `gc_9_4_3_offset.h`, and with AMDGPU register access helpers elsewhere in the driver. This file itself provides field encodings only; it does not define register addresses or access functions.

Major register groups in this chunk:

- TCP/UTCL1 and TCP diagnostics: `TCP_UTCL1_STATUS`, `TCP_DSM_CNTL2`, `TCP_PERFCOUNTER_FILTER`, and `TCP_PERFCOUNTER_FILTER_EN`.
- GDS per-VMID resources under `addressBlock: xcd0_gc_gdspdec`: `GDS_VMID{0..15}_BASE`, `GDS_VMID{0..15}_SIZE`, `GDS_GWS_VMID{0..15}`, `GDS_OA_VMID{0..15}`, reset masks, context-switch status/counters, and GDS enhancement/restore controls.
- RAS signature registers under `addressBlock: xcd0_gc_rasdec`: `RAS_SIGNATURE_CONTROL`, `RAS_SIGNATURE_MASK`, and block-specific signature registers for SX, DB, PA, VGT, SQ, SC, IA, SPI, TA, TD, CB, and BCI.
- Graphics/depth/raster registers under `addressBlock: xcd0_gc_gfxdec0`: DB render/depth/stencil state, HTILE and Z/stencil base high/low pieces, scissor/window/clip rectangles, color buffer target and shader masks, raster configuration, CP context IDs, viewport/scissor/Z ranges, clip viewport scale/offset registers, user clip planes, and pixel shader input controls.

## Control Flow

There is no runtime control flow. The only ordering is textual declaration order, which mirrors hardware register group ordering from the generated source. C compilation sees these as constants after preprocessing.

The repeated register families imply external iteration patterns but do not implement them here. Examples include VMID-indexed GDS resources, viewport-indexed `PA_SC_VPORT_*` and `PA_CL_VPORT_*` registers, and attribute-indexed `SPI_PS_INPUT_CNTL_*` registers.

## State Model

The chunk models hardware register state as bit positions and masks. The important state categories visible here are:

- Fault and diagnostic state: `TCP_UTCL1_STATUS` exposes fault, retry, PRT, and timeout detection bits; `TCP_DSM_CNTL2` exposes RAM/FIFO error-injection controls and inject delay.
- Performance counter filtering state: `TCP_PERFCOUNTER_FILTER` encodes buffer/flat/dimension/data-format/numeric-format/sample/opcode/cache/compression/address filters, while `TCP_PERFCOUNTER_FILTER_EN` independently enables those filter dimensions.
- GDS allocation and reset state: VMID base/size windows, GWS base/size allocations, ordered-append masks, GWS resource reset bits, OA reset masks, and GDS context-switch counters/status.
- RAS signature state: signature control/mask and per-block signature fields used for hardware error detection or validation.
- DB and raster state: depth/stencil render control, overrides, depth bounds, clear values, Z/stencil buffer base addresses, compression/HTILE metadata, DFSM control, and coherent destination bases.
- Screen and viewport state: screen/window/generic/viewport scissors, clip rectangles, edge rules, raster config, tile steering, grid registers, viewport scale/offset/Z range, and user clip plane coefficients.
- Pixel shader input state: `SPI_PS_INPUT_CNTL_0` through `_19` encode interpolation/source offset controls such as default values, flat shade, cylindrical wrap, point-sprite texture, duplicate, FP16 interpolation mode, second-attribute defaults, and attribute-valid bits.

## Dependencies

This header fragment depends on standard C preprocessing only. It is normally included by AMDGPU driver code that also has access to:

- Register offset/address definitions from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`.
- Generic AMDGPU register read/write and field packing helpers in the wider driver tree.
- Hardware documentation or generated register databases that define the semantic meaning and legal values for each field.

No local include directives, typedefs, enums, function declarations, or external symbols are introduced inside this line range.

## Risks

- The chunk begins in the middle of `TCP_UTCL1_CNTL2`; only the final mask definitions for that register are visible in this range. Any full-register analysis must include the previous chunk for its comment marker and shift definitions.
- The chunk ends after `SPI_PS_INPUT_CNTL_19__ATTR1_VALID_MASK`; `SPI_PS_INPUT_CNTL_20` starts immediately after the requested range and is not part of this report.
- Because these are generated constants, manual edits are high risk. A one-bit mismatch between a `__SHIFT` and its corresponding `_MASK` can silently corrupt hardware programming.
- Many repeated register families rely on consistent numeric suffixes. Copy/paste or generator defects in one suffix would be difficult to detect by type checking because all macros are untyped integer constants.
- The `L` suffix makes masks `long` constants. On supported kernel builds this is conventional, but external tooling that assumes fixed-width unsigned values should normalize them explicitly.
- Reserved or `UNUSED` fields appear in several places. Consumers should avoid writing nonzero values to reserved fields unless hardware documentation explicitly requires it.

## Unresolved Cross-Chunk References

- `TCP_UTCL1_CNTL2` is split across the previous line range. The visible lines 16936-16937 contain only `THRASHING_TIMEOUT_PROTECT_ENABLE_MASK` and `THRASHING_ENABLE_MASK`, while the preceding shift definitions and earlier masks are outside this chunk.
- Later `SPI_PS_INPUT_CNTL_*` registers, starting with `SPI_PS_INPUT_CNTL_20`, are outside this chunk. Any complete summary of the SPI pixel shader input-control family must merge with the next chunk.
- Address offsets for every register named here live outside this file in the companion offset header. This chunk alone cannot identify MMIO addresses.
- Driver call sites that consume these macros are outside the requested range, so write ordering, synchronization, locking, and validation behavior must be researched in consumer code or merged per-file analysis.
