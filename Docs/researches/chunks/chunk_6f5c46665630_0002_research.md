# Chunk Research: chunk_6f5c46665630_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_sh_mask.h`
Line range: 4332-8717

## Scope

This chunk is a contiguous block of 4,386 preprocessor definitions from an AMD GFX 6.0 register bitfield mask header. Every line in the range is a `#define`; there are no functions, structs, enums, includes, conditionals, or comments in this slice. The exported surface is generated-style C preprocessor constants that pair each hardware register field with a `<REGISTER>__<FIELD>_MASK` value and a matching `<REGISTER>__<FIELD>__SHIFT` value.

The range starts inside the `GDS_DEBUG_REG0` field list and ends inside the `SQ_BUF_RSRC_WORD1` buffer-resource descriptor field list. It covers register-field metadata for GDS, GRBM, IA, PA_CL, PA_SC, PA_SU, RAS, RLC, SCRATCH, SETUP, SPI, and the beginning of SQ buffer resource words.

## APIs Defined In This Chunk

The API is entirely macro-based. Downstream driver code can include this header and use the mask/shift constants to build, update, extract, or decode 32-bit GPU register values. For a field named `FOO__BAR`, the intended access pattern is normally:

- mask with `FOO__BAR_MASK`
- shift by `FOO__BAR__SHIFT`
- combine with register offsets and MMIO helpers declared elsewhere

Major register groups visible in this chunk:

- `GDS_*`: global data share debug/status fields, GWS resource fields, SEC/DED counters, OA DED flags, performance counters, read/write data paths, and write completion fields.
- `GRBM_*`: graphics register bus manager CAM, debug, snapshot readiness, clocking, broadcast/indexing, interrupts, performance counters, read-error reporting, scratch registers, soft reset, status, and idle timing fields.
- `IA_*`: input assembler control/status, debug registers, multi-VGT parameters, performance counters, and VMID override fields.
- `PA_CL_*`: clipper and viewport transform fields, including clip controls, NaN/Inf behavior, user clip planes, viewport scales/offsets for indices 0-15, VS output controls, and VTE controls.
- `PA_SC_*`: scan converter anti-aliasing, sample locations, centroid priority, clip rectangles, edge rules, scissor rectangles, line state, mode controls, raster config, viewport depth limits, window offset, and performance counter fields.
- `PA_SU_*`: setup unit line/point/polygon offset, primitive filter, screen mode, vertex control, debug, and performance counter fields.
- `RAS_*`: signature control, mask, and per-block signature registers for BCI, CB, DB, IA, PA, SC, SPI, SQ, SX, TA, TD, and VGT.
- `RLC_*`: run-list controller power-gating, clock-gating, load balancing, memory controller, SERDES, SMU interaction, status, microcode, and performance monitor fields.
- `SCRATCH_*`: scratch address, scratch registers 0-7, and scratch mask fields.
- `SETUP_DEBUG_REG*`: setup/debug visibility fields.
- `SPI_*`: shader processor interpolator arbitration, barycentric/interpolation controls, debug/busy state, GDS credits, load-balance fields, performance counters, PS input controls, shader program addresses/resources, trap addresses, user data registers, export formats, temporary ring sizing, and slave debug busy fields.
- `SQ_*`: the beginning of shader queue buffer resource descriptor definitions, including `SQ_ALU_CLK_CTRL`, `SQ_BUF_RSRC_WORD0`, and the visible portion of `SQ_BUF_RSRC_WORD1`.

Repeated indexed API families are prominent. Examples include viewport registers for 16 viewport slots, `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`, shader user data registers 0-15 for ES/GS/HS/LS/PS/VS stages, and performance counter high/low/select register families.

## Control Flow

There is no runtime control flow in this chunk. The only evaluation model is C preprocessor substitution at compile time.

The implicit data flow is mechanical:

1. A register programming site chooses a hardware register using address definitions from companion headers.
2. It uses one or more `*_MASK` constants from this file to isolate or clear bitfields.
3. It uses the matching `*__SHIFT` constant to align values into or out of those fields.
4. The resulting 32-bit value is passed to register access helpers outside this file.

The chunk itself has no branches, no macro functions, and no conditional compilation. Its ordering follows register namespace order rather than executable order.

## State And Data Effects

This chunk defines no storage and mutates no state directly. The constants describe externally visible GPU register state:

- debug and busy flags report state in GDS, GRBM, IA, PA, setup, SPI, and SPI slave logic;
- control fields configure clipping, viewport transforms, scan conversion, rasterization, shader input interpolation, shader resources, power gating, clock gating, and RLC behavior;
- performance counter fields select and read counter data;
- read/write data path macros describe register fields used by GDS and scratch interfaces;
- RAS signature fields expose hardware signature/checking state.

Correct state interpretation depends on consumers applying the mask and shift together. A mask without its matching shift can produce wrong packed values, and a shift without the correct mask can leak adjacent field bits.

## Dependencies

This chunk depends on the surrounding header for the include guard and license, which appear earlier in the file. It has no local include dependencies in the requested range.

External dependencies are semantic rather than syntactic:

- companion GFX 6.0 register offset headers define the register addresses that correspond to these field masks;
- AMDGPU/DRM register access helpers perform the actual MMIO reads and writes;
- hardware documentation or generated register databases define the authoritative bit layouts;
- C preprocessor users expect hexadecimal constants with an `L` suffix and 32-bit register semantics;
- adjacent chunks complete split register definitions at the beginning and end of this range.

The constants are likely consumed throughout AMD GPU initialization, command processor setup, shader stage programming, power management, debug, performance counter, and error-reporting code, but those consumers are outside this header slice.

## Risks And Invariants

- The macro names encode the register and field identity. Renaming any macro is an API break for all driver code that references the generated name.
- The mask and shift for each field must remain paired. A typo in either value can silently program the wrong hardware bits.
- Many fields are part of repeated register families. Inconsistent values across indexed variants, such as viewport slots, shader user data slots, or PS input controls, can create hard-to-debug per-slot rendering failures.
- Some fields overlap intentionally only through reserved/unused/spare definitions, while functional fields should not overlap within a register. Consumers must treat `UNUSED` and `spare` masks as documentation of reserved areas, not as general-purpose writable bits.
- Several status/debug registers expose busy, ready, error, FIFO, and power-gating state. Misinterpreting active-high bits or clearing fields with a full-register write can affect hardware bring-up and diagnostics.
- RLC, GRBM soft reset/status, power-gating, and clock-gating fields are especially sensitive because they coordinate GPU block availability. Incorrect masks can cause hangs, failed idle waits, or incomplete resets.
- Shader program resource fields define VGPR/SGPR counts, priority, floating-point mode, scratch/trap/user-SGPR enablement, and stream-out behavior. Incorrect packing can produce shader launch failures or wrong rendering.
- The file appears generated. Manual edits risk divergence from the hardware register database and from companion address/header files.

## Unresolved Cross-Chunk References

- The chunk begins after earlier `GDS_DEBUG_REG0` fields. Lines before 4332 define additional fields such as `buff_write`, `cstate`, `flush_request`, and `last_pixel_ptr`, so the complete `GDS_DEBUG_REG0` layout must be read from the previous chunk.
- The chunk ends before `SQ_BUF_RSRC_WORD2` and the remainder of SQ resource descriptor definitions. The complete SQ buffer resource API continues in the next chunk.
- Register address macros are not in this chunk. To map these masks to MMIO addresses, the corresponding GFX 6.0 offset header must be consulted.
- Macro consumers are not visible here. The practical semantics of individual fields, reset requirements, and safe write sequences must be resolved from AMDGPU driver code and hardware documentation.
- The merged per-file report should connect this chunk with the rest of `gfx_6_0_sh_mask.h` to describe the full register namespace coverage and any file-level generation conventions.
