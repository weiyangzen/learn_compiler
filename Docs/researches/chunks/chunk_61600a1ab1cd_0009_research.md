# Chunk Research: chunk_61600a1ab1cd_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 19909-22389

## Scope

This chunk is part of a generated AMD GC 10.3 register bitfield mask header. It exports preprocessor constants only: each register field normally has a `__SHIFT` macro and a matching `_MASK` macro, with comments naming the register block. There are no C functions, structs, enums, storage definitions, inline helpers, or executable statements in this range.

The slice starts in the middle of `DB_DEPTH_VIEW` and ends in the middle of `CB_BLEND4_CONTROL`, so the first and last register definitions are incomplete within this chunk.

## APIs And Exported Macro Families

The public API is the macro namespace consumed by AMDGPU/SMU/KFD GC 10.3 code after including `gc_10_3_0_sh_mask.h`, usually alongside `gc_10_3_0_offset.h`. The exported constants describe bit positions and masks for programming 32-bit GPU registers with helpers such as field insert/extract macros elsewhere in the driver tree.

Major register families visible here:

- Depth buffer and DB state: partial `DB_DEPTH_VIEW`, `DB_RENDER_OVERRIDE`, `DB_RENDER_OVERRIDE2`, `DB_HTILE_DATA_BASE`, `DB_DEPTH_SIZE_XY`, depth bounds, clear values, `DB_DFSM_CONTROL`, `DB_Z_INFO`, `DB_STENCIL_INFO`, Z/stencil read and write bases, high address bits, `DB_RMI_L2_CACHE_CONTROL`, `DB_STENCIL_CONTROL`, `DB_STENCILREFMASK`, and `DB_STENCILREFMASK_BF`.
- Scissor, raster, and viewport state: screen/window/generic scissors, clip rectangles 0-3, edge rule, hardware screen offset, viewport scissors 0-15, viewport Z min/max 0-15, `PA_SC_RASTER_CONFIG`, `PA_SC_RASTER_CONFIG_1`, screen extent control, and tile steering override.
- Coherency and base registers: `TA_BC_BASE_ADDR`, high address halves, and `COHER_DEST_BASE_*` registers.
- Command processor and context registers: `CP_PERFMON_CNTX_CNTL`, `CP_PIPEID`, `CP_RINGID`, `CP_VMID`, `CONTEXT_RESERVED_REG0/1`.
- Vertex index registers: `VGT_MAX_VTX_INDX`, `VGT_MIN_VTX_INDX`, `VGT_INDX_OFFSET`, and `VGT_MULTI_PRIM_IB_RESET_INDX`.
- Color buffer and blend state: `CB_TARGET_MASK`, `CB_SHADER_MASK`, `CB_RMI_GL2_CACHE_CONTROL`, blend constants, `CB_DCC_CONTROL`, coverage output control, `SX_*` downconvert/blend optimization registers, `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`, `CB_BLEND0_CONTROL` through partial `CB_BLEND4_CONTROL`.
- Shader processor interpolation and export state: user clip plane registers, `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`, `SPI_VS_OUT_CONFIG`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, interpolation control, PS input control, barycentric control, temp ring sizing, shader index/position/Z/color export formats.

There are 2157 `#define` lines in the requested range. Naming is regular: `REGISTER__FIELD__SHIFT` gives the least-significant bit and `REGISTER__FIELD_MASK` gives the already-positioned mask. Full-width value registers commonly expose shift `0x0` with mask `0xFFFFFFFFL`; high address registers often expose low-width masks such as `0x000000FFL`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order, grouped by register comment. Compile-time consumers rely on macro expansion and on the C preprocessor include guard defined at file scope outside this chunk.

The effective programming flow implied by these macros is external: driver code composes register values by shifting field values according to `__SHIFT`, masking with `_MASK`, then writes those values to offsets defined in the paired offset header. This chunk itself does not validate values, perform writes, or sequence hardware operations.

## State Model

The chunk models hardware register state, not software state. Important state domains include:

- DB depth/stencil format, compression, cache policy, clear, read/write base, and override flags.
- Raster/scissor/viewport state for screen, window, clip rects, generic scissor, and 16 viewports.
- SPI pixel shader interpolation, PS input attribute routing, barycentric setup, temporary ring sizing, and shader export format state.
- SX/CB output conversion, blend optimization, DCC controls, target masks, shader masks, and per-MRT blend controls.
- CP context identity and VM/ring/pipe selector state.

The constants are immutable at compile time. Any mutable state is in GPU registers programmed by other driver code. Reserved fields are exposed as named `FIELD_*` or `RESERVED_FIELD_*` masks, which indicates that generated data preserved undocumented or reserved bit locations.

## Dependencies And Integration

This header depends on:

- The file-level include guard and license/header boilerplate outside the chunk.
- Register offset definitions in `gc_10_3_0_offset.h`; these masks identify fields but not register addresses.
- Common AMDGPU register helpers and write paths that combine offsets and masks, such as `REG_SET_FIELD`-style helpers in the broader driver.
- GC 10.3 include sites, observed in `amdgpu_amdkfd_gfx_v10_3.c`, `amdgpu_sdma.c`, `gfxhub_v2_1.c`, `sdma_v5_2.c`, and `vangogh_ppt.c`.
- Adjacent ASIC generations' mask headers, which share similarly named fields but may not have identical fields or bit layouts.

Within this repository slice, direct non-header uses of the exact chunk macros were not found by a targeted search. That suggests these definitions are exported for hardware programming compatibility and may be consumed by generated code, build variants, downstream code, or paths outside the searched subset.

## Risks

- Bitfield constants are hardware contracts. A wrong shift or mask can silently program unrelated register bits, causing rendering corruption, hangs, cache coherency faults, or invalid memory addressing.
- The chunk exposes many repeated register families (`SPI_PS_INPUT_CNTL_0..31`, viewport/scissor 0..15, MRT 0..7). Mechanical copy/paste or generator errors can affect only one index and be hard to notice in review.
- Some indexed families are not perfectly uniform. For example, later `SPI_PS_INPUT_CNTL_*` entries omit some fields present in earlier entries, so code generation or manual assumptions that all 32 entries have identical fields would be unsafe.
- Several fields control compression, cache allocation, big-page behavior, DCC, HTILE, and read/write base addresses. Misprogramming these fields has higher impact than ordinary draw-state errors because it can affect memory interpretation and coherency.
- Reserved field macros make it possible for callers to write undocumented bits. Consumers should preserve reset/default values unless hardware documentation explicitly permits changing them.
- Macro suffixes use `L` integer constants. On common kernel targets this is fine, but consumers should still use unsigned/register-width operations where sign or width could matter for high-bit masks such as `0x80000000L`.
- The chunk begins and ends mid-register. Any automated documentation, validation, or merge logic must combine adjacent chunks before asserting completeness for `DB_DEPTH_VIEW` or `CB_BLEND4_CONTROL`.

## Unresolved Cross-Chunk References

- Lines before 19909 contain the start of `DB_DEPTH_VIEW`, including its comment and initial field definitions. This chunk only contains the later `DB_DEPTH_VIEW` shifts and masks.
- Lines after 22389 contain the remainder of `CB_BLEND4_CONTROL`, likely including `ENABLE`, `DISABLE_ROP3`, and all masks for that register, plus later `CB_BLEND5_CONTROL` and following registers.
- The file-level include guard, file provenance, and full address-block organization are outside this chunk and should be handled by the merged per-file report.
- The paired `gc_10_3_0_offset.h` file is required to map these field masks to concrete register addresses; it is not part of this chunk.
- Semantic meanings of enumerated field values, such as blend functions, Z/stencil formats, cache policy encodings, and SPI interpolation modes, are not defined here and require hardware docs or adjacent driver code.
