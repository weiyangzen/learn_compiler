# Chunk Research: chunk_ca00f5ed4b49_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 14612-17210

## Scope

This chunk is a middle slice of the generated GC 9.1 register shift/mask header for AMDGPU. It contains C preprocessor constants for bitfield shifts and masks only; there are no functions, structs, enums, inline helpers, or executable statements.

The requested line range begins inside the `GC_EDC_STATUS` register group, immediately after its comment at line 14611, and ends inside the `SPI_PS_INPUT_CNTL_14` register group before its final three mask macros at lines 17211-17213. Within the range, address block comments identify `gc_tcpdec`, `gc_gdspdec`, `gc_rasdec`, and `gc_gfxdec0`; the opening EDC/CAC registers before `gc_tcpdec` continue a block that started earlier.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,137 visible `#define` lines: 1,070 shift macros and 1,067 mask macros. The mismatch is caused by the chunk boundaries splitting complete register groups.
- Each register field is represented as a shift count and a raw bit mask, usually with a `L` suffix, for use by register programming helpers and manual bit packing.

Major visible register families include:

- EDC, DIDT, CAC, and SE CAC controls: `GC_EDC_STATUS`, `GC_EDC_OVERFLOW`, `GC_EDC_ROLLING_POWER_DELTA`, `GC_DIDT_DROOP_CTRL`, `GC_EDC_DROOP_CTRL`, `GC_CAC_IND_INDEX/DATA`, `SE_CAC_CGTT_CLK_CTRL`, and `SE_CAC_IND_INDEX/DATA`.
- TCP decode/cache and UTCL1 controls: watchpoint address/control registers `TCP_WATCH0..3_*`, `TCP_GATCL1_CNTL`, `TCP_ATC_EDC_GATCL1_CNT`, `TCP_GATCL1_DSM_CNTL`, `TCP_CNTL2`, `TCP_UTCL1_CNTL1`, `TCP_UTCL1_CNTL2`, `TCP_UTCL1_STATUS`, and `TCP_PERFCOUNTER_FILTER(_EN)`.
- GDS decode state: per-VMID `GDS_VMID0..15_BASE/SIZE`, `GDS_GWS_VMID0..15`, `GDS_OA_VMID0..15`, `GDS_GWS_RESET0/1`, `GDS_GWS_RESOURCE_RESET`, `GDS_COMPUTE_MAX_WAVE_ID`, OA reset/mask registers, GDS enhance/restore, and compute/graphics context-switch status/counters.
- RAS signature registers: signature control/mask and per-block signature words for SX, DB, PA, VGT, SQ, SC, IA, SPI, TA, TD, CB, and BCI.
- GFX DB/PA/CB/SPI state: DB render/depth/stencil controls, depth/stencil buffer base and clear registers, screen/window/generic/viewport scissor rectangles, viewport Z ranges, raster configuration, coherent destination bases, blend constants, DCC control, stencil reference masks, clip viewport scale/offset registers, user clip-plane coefficients, and pixel-shader input controls.

The repeated indexed families are significant API surface. Examples include 16 VMID base/size pairs, 16 GWS and OA VMID registers, 64 GWS resource reset bits split across two registers, 16 viewport scissor pairs, 16 viewport Z min/max pairs, 16 sets of clip viewport scale/offset values, six user clip planes with XYZW components, and `SPI_PS_INPUT_CNTL_0` through the visible part of `SPI_PS_INPUT_CNTL_14`.

## Control Flow

There is no direct runtime control flow. These macros affect execution only when included by AMDGPU code that reads, writes, or composes SOC15/GC registers.

The typical consuming flow is:

1. A source file includes the matching GC 9.1 offset header and, when field-level updates are needed, this shift/mask header.
2. Code chooses a register offset macro from `gc_9_1_offset.h` and a field macro pair from this file.
3. A helper or open-coded expression clears bits with `<FIELD>_MASK`, shifts a value by `<FIELD>__SHIFT`, and writes the resulting register word through MMIO helpers such as SOC15 register accessors.
4. Hardware behavior changes in the selected GC block: cache/TLB control, GDS resource partitioning/reset, RAS signature capture, depth/stencil state, scissor/viewport setup, rasterization, blending, or SPI pixel-shader input interpolation.

The visible repository includes `gc_9_1_offset.h` in `psp_v10_0.c`, while the broad GFX v9 path uses related GC 9.x register definitions and applies GC 9.1 golden settings in `gfx_v9_0.c`. Direct inclusion of this exact `gc_9_1_sh_mask.h` was not visible in the searched C files, so some consumption may be generated, conditional, or absent in this source snapshot.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- The constants describe mutable hardware register state. Consumers can use them to update fault/status bits, invalidate or force cache behavior, configure performance filters, partition GDS resources by VMID, reset GWS/OA resources, select RAS signature capture, and program graphics pipeline state.
- Status-oriented fields include `GC_EDC_STATUS`, `GC_EDC_OVERFLOW`, `TCP_UTCL1_STATUS`, context-switch status/counter fields, and RAS signature words.
- Control-oriented fields include droop/throttle enables and thresholds, TCP watchpoint validity and VMID selection, UTCL1 invalidation/force-miss controls, GDS reset masks, DB render/depth/stencil overrides, scissor and raster configuration, CB target/shader masks, and SPI input interpolation/validity flags.
- Repeated instance numbering is part of the data contract. For example, `PA_SC_VPORT_SCISSOR_0_TL` through `PA_SC_VPORT_SCISSOR_15_BR` and `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_14` are separate macro names even when their field layouts are identical.

## Dependencies

- The companion offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`; it supplies register addresses while this file supplies field positions.
- The include guard and license for `gc_9_1_sh_mask.h` are outside this chunk, earlier in the file.
- AMDGPU register access depends on SOC15/GFX infrastructure outside this chunk, including register offset macros, hardware IP instance selection, and MMIO helpers/macros such as `WREG32_SOC15`, `RREG32_SOC15`, and register-update helpers.
- Closely related generated headers for GC/GFX generations, such as `gc_9_0_sh_mask.h` and older `gca/gfx_*_sh_mask.h`, define similar field names. Those can be useful for comparison but are not substitutes for the GC 9.1 contract.
- The register semantic source of truth is external to this generated header, likely AMD's register database or generator inputs; only the emitted bit positions and masks are visible here.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A changed shift or mask can silently update the wrong hardware bits while still compiling.
- Each field's shift and mask must remain consistent. For example, a mask should cover the bit range implied by its shift and field width; this chunk does not provide types or runtime checks to enforce that.
- Macro names are part of the API. Token-pasting users and register table initializers can break if a register prefix, field name, instance number, or suffix spelling changes.
- Repeated register families must stay aligned across instances. Copy/paste or generator errors in one VMID, viewport, clip plane, GWS resource, or SPI input control instance would be hard to detect by local syntax checks.
- Some adjacent chunks are required for complete register groups. This range starts after the `//GC_EDC_STATUS` comment and ends before the final `SPI_PS_INPUT_CNTL_14` masks, so standalone validation of comment-to-field grouping or shift/mask pairing will produce false positives unless cross-chunk context is included.
- Values are 32-bit register masks with `L` suffixes. Porting or formatting tools must preserve unsigned bit patterns such as high-bit masks (`0x80000000L`) and full-register masks (`0xFFFFFFFFL`).
- Because the file is generated, manual edits are risky unless regenerated from the same source database and checked against the matching offset/default headers.

## Unresolved Cross-Chunk References

- Lines before 14612 contain the file license, include guard, earlier GC 9.1 field definitions, and the `//GC_EDC_STATUS` group comment that labels the first four macros in this chunk.
- Lines after 17210 contain the remaining `SPI_PS_INPUT_CNTL_14` masks, `SPI_PS_INPUT_CNTL_15`, later GC 9.1 register field definitions, and the closing include guard.
- The matching offsets, reset defaults, and any register-address base calculations are outside this chunk; field masks alone cannot identify absolute MMIO addresses.
- The code paths that program these fields are outside this line range, including AMDGPU GFX, PSP, RAS, performance counter, and command submission paths.
- Hardware-level semantics for reserved bits, write-one-to-clear fields, status latching, and legal field values are not encoded in this header and must be verified against the ASIC register specification or consuming driver code.
