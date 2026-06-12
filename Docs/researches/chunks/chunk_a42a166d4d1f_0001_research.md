# Chunk Research: chunk_a42a166d4d1f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_sh_mask.h`
Line range: 1-4331

## Scope and Purpose

This chunk is the opening portion of the AMD GFX 6.0 shader/register mask header. It contains the license header, include guard `GFX_6_0_SH_MASK_H`, and a generated-style sequence of C preprocessor constants for hardware register bitfields. The exported contract is entirely macro-based: each visible register field is represented by a `<REGISTER>__<FIELD>_MASK` constant and a matching `<REGISTER>__<FIELD>__SHIFT` constant.

No functions, structs, enums, or executable logic are defined in this chunk. The header is consumed by Southern Islands / GFX6 AMDGPU and power-management code together with address headers such as `gca/gfx_6_0_d.h`. The address header supplies register offsets like `mmGB_ADDR_CONFIG`; this mask header supplies field encodings used to clear, set, or decode fields inside those registers.

## API Surface

The chunk exports preprocessor macros for these main register families:

- Header guard and initial debug read field: `GFX_6_0_SH_MASK_H`, `BCI_DEBUG_READ__DATA`.
- Color buffer blend state: `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, plus constant blend color registers `CB_BLEND_ALPHA`, `CB_BLEND_BLUE`, `CB_BLEND_GREEN`, and `CB_BLEND_RED`.
- Color buffer render targets: repeated `CB_COLOR0_*` through `CB_COLOR7_*` field groups for `ATTRIB`, `BASE`, clear words, `CMASK`, `FMASK`, `INFO`, `PITCH`, `SLICE`, and `VIEW`.
- Color buffer global control/debug/performance state: `CB_COLOR_CONTROL`, `CB_DEBUG_BUS_13` through `CB_DEBUG_BUS_18`, `CB_HW_CONTROL*`, `CB_PERFCOUNTER*`, `CB_SHADER_MASK`, and `CB_TARGET_MASK`.
- Shader/backend configuration and clock-gating controls: `CC_GC_SHADER_ARRAY_CONFIG`, `CC_RB_BACKEND_DISABLE`, `CC_RB_DAISY_CHAIN`, `CC_RB_REDUNDANCY`, `CC_SQC_BANK_DISABLE`, `CGTS_*`, and `CGTT_*` clock control registers for BCI, CP, GDS, IA, PA, PC, RLC, SC, SPI, SQ, SX, TCI, TCP, and VGT blocks.
- Clipper debug state: `CLIPPER_DEBUG_REG00` through `CLIPPER_DEBUG_REG19`.
- Compute dispatch/programming state: `COMPUTE_DIM_*`, `COMPUTE_DISPATCH_INITIATOR`, `COMPUTE_NUM_THREAD_*`, `COMPUTE_PGM_*`, `COMPUTE_RESOURCE_LIMITS`, `COMPUTE_START_*`, `COMPUTE_STATIC_THREAD_MGMT_SE*`, `COMPUTE_TBA/TMA`, `COMPUTE_TMPRING_SIZE`, `COMPUTE_USER_DATA_0` through `COMPUTE_USER_DATA_15`, and `COMPUTE_VMID`.
- Command processor state: many `CP_*` masks for CE/ME/PFP queues, DMA commands, coherency control, interrupts and ring state, microcode access, performance counters, scratch registers, semaphores, stream-out counters, and primitive/invocation counters.
- Depth buffer and stencil state: `DB_ALPHA_TO_MASK`, `DB_CGTT_CLK_CTRL_0`, `DB_COUNT_CONTROL`, `DB_DEBUG*`, `DB_DEPTH_*`, `DB_EQAA`, `DB_HTILE_*`, `DB_PERFCOUNTER*`, `DB_RENDER_*`, `DB_SHADER_CONTROL`, `DB_STENCIL*`, `DB_SUBTILE_CONTROL`, `DB_WATERMARKS`, `DB_Z_*`, and z-pass counters.
- Global graphics tiling/configuration state: `GB_ADDR_CONFIG`, `GB_BACKEND_MAP`, `GB_EDC_MODE`, `GB_GPU_ID`, and `GB_TILE_MODE0` through `GB_TILE_MODE31`.
- User-visible graphics configuration and early GDS state: `GC_USER_RB_BACKEND_DISABLE`, `GC_USER_SHADER_ARRAY_CONFIG`, `GDS_ATOM_*`, `GDS_CNTL_STATUS`, `GDS_CONFIG`, `GDS_DEBUG_CNTL`, `GDS_DEBUG_DATA`, and the beginning of `GDS_DEBUG_REG0`.

Notable public field contracts visible in this chunk include:

- `GB_ADDR_CONFIG__ROW_SIZE_MASK` / `GB_ADDR_CONFIG__ROW_SIZE__SHIFT` and `GB_ADDR_CONFIG__NUM_SHADER_ENGINES_MASK` / `GB_ADDR_CONFIG__NUM_SHADER_ENGINES__SHIFT`, used by GFX6 initialization to derive tiling configuration from memory and ASIC topology.
- `CP_COHER_CNTL__*` masks for selecting color buffer, depth buffer, texture cache, shader cache, and destination-base coherency actions.
- `DB_DEPTH_CONTROL__*` masks for depth/stencil enable, write enable, comparison functions, and color-write behavior on depth pass/fail.
- Repeated `CB_COLORn_INFO__*` masks for color render-target format, number type, compression, fast clear, endian, blend optimization, and FMASK compression behavior.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control is the include guard:

- `#ifndef GFX_6_0_SH_MASK_H`
- `#define GFX_6_0_SH_MASK_H`

The visible range does not include the closing `#endif`, so the guard is opened here and closed in a later chunk of the same file.

Runtime control flow is created by includers. For example, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v6_0.c` includes this header and uses masks/shifts while programming registers. In GFX6 initialization, `gb_addr_config` is cleared with `GB_ADDR_CONFIG__ROW_SIZE_MASK`, populated with values shifted by `GB_ADDR_CONFIG__ROW_SIZE__SHIFT`, then written to several hardware address-configuration registers. This chunk therefore supplies constants that affect register programming flow, but the decisions and register writes live outside the header.

## State Model

The header has no storage state of its own. Its macros describe packed hardware state:

- `*_MASK` constants select bit ranges in 32-bit register values.
- `*__SHIFT` constants define the low bit position used to encode or decode a field.
- Full-width data registers use masks such as `0xffffffffL` with shift `0`.
- Reserved or unused fields are explicitly named in some groups, especially `GDS_ATOM_*` and `GDS_DEBUG_*`, which helps callers preserve or inspect reserved bit ranges.

The state represented by the macros spans multiple GPU hardware blocks:

- Color buffer state for blending, render-target metadata, compression, masks, and performance counters.
- Command processor state for queues, rings, interrupts, DMA, coherency, fences, semaphores, scratch, and counters.
- Depth/stencil state for z/stencil storage, htile, render overrides, shader control, EQAA, and z-pass counters.
- Global memory/tiling state for pipe, bank, row, shader-engine, GPU, tile-mode, sample-split, and pipe-config encodings.
- GDS atomic/debug state for global data-share operations and status bits.

Because these are register encodings, correctness depends on matching the exact GFX6 hardware specification. A wrong mask or shift can silently program the wrong hardware bits.

## Dependencies and Integration

Direct dependencies inside this chunk are minimal:

- The chunk relies only on the C preprocessor and integer literal syntax.
- It has no `#include` directives.
- It uses the Linux/DRM convention of paired generated ASIC register headers: `_d.h` files provide register addresses, while `_sh_mask.h` files provide field masks and shifts.

Observed in-repository includers include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v6_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/si.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/dce_v6_0.c`
- `sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.c`
- `sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/si_smc.c`

The macros must integrate with register names from `gca/gfx_6_0_d.h` and with related block headers under `bif`, `gmc`, `oss`, `dce`, and `smu`. The same macro naming style appears in later generation headers such as `gfx_8_0_sh_mask.h`, so consumers may rely on stable naming patterns across ASIC generations.

## Risks

- Hardware mismatch risk: these constants are low-level hardware ABI. Any incorrect mask/shift can corrupt register programming, cause hangs, break rendering, or misconfigure memory tiling.
- Global macro namespace risk: all exported names are unscoped preprocessor macros. Including multiple ASIC-generation mask headers in one translation unit can create collisions where register names are reused across generations.
- Literal typing risk: many masks use an `L` suffix, including high-bit masks such as `0x80000000L`. On Linux-supported targets this is normally safe, but misuse in signed arithmetic or non-32-bit assumptions could still produce bugs in external consumers.
- Repetition drift risk: many register families are repeated for indices 0-7 or 0-31. Manual edits are error-prone because one inconsistent field in a repeated group may compile cleanly while only affecting a specific render target or tile mode.
- Include-boundary risk: this chunk opens the header guard but does not close it. Partial extraction or malformed chunk merging would produce an unterminated include guard.
- Reserved-field risk: macros named `UNUSED` expose reserved bits. Callers should avoid setting those fields unless hardware documentation requires it.

## Unresolved Cross-Chunk References

- The include guard closure is outside this line range.
- The chunk ends in the middle of the `GDS_DEBUG_REG0` register definition group. Visible fields include `buff_write`, `cstate`, `flush_request`, and `last_pixel_ptr`; remaining `GDS_DEBUG_REG0` fields likely continue in the next chunk.
- Later GDS per-VMID, graphics, shader, SPI, SQ, texture, VGT, and other GFX6 register masks are not visible here and must be researched in later chunks before producing a full-file report.
- Address definitions for these registers are not in this header; they are expected from companion files such as `gca/gfx_6_0_d.h`.
- Semantic meanings of numeric field values, such as blend factors, compare functions, pipe configuration encodings, and tile modes, are not defined here. They may be provided by enum headers such as `gca/gfx_7_2_enum.h`, `si_enums.h`, hardware documentation, or caller-side constants.
