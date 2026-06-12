# Chunk Research: chunk_5a0546838b59_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`, lines 5206-7721

## Scope

This chunk is part of a generated AMD DCN 3.0.0 register-offset header. It contains preprocessor constants only: every hardware register symbol is expressed as a `#define mm... <offset>` paired with a `#define mm..._BASE_IDX 2`. There are no functions, structs, declarations with storage, or executable statements in this range.

The line range starts inside the tail of the DPP1 color-management block and then covers most of the replicated DPP2, DPP3, DPP4, and beginning of DPP5 display pipe register map:

- Lines 5206-5214: tail of `CM1` 3D LUT output/test-debug offsets.
- Lines 5218-5236: `DC_PERFMON13` performance-counter offsets for DPP1.
- Lines 5240-5905: DPP2 blocks for DPP top, CNVC config/cursor, DSCL scaler, color management, and `DC_PERFMON14`.
- Lines 5931-6597: equivalent DPP3 blocks and `DC_PERFMON15`.
- Lines 6623-7289: equivalent DPP4 blocks and `DC_PERFMON16`.
- Lines 7315-7721: DPP5 blocks through the early `CM5_CM_BLNDGAM_RAMA_*` registers; the DPP5 color-management block continues after this chunk.

## APIs And Register Contracts

The exported API surface is the macro namespace included by DCN display code. Consumers use these names as stable symbolic register identifiers, usually combined with generated shift/mask headers and register access wrappers.

Main macro families visible in this chunk:

- `mmDPP_TOP{2,3,4,5}_*`: per-DPP top-level control, soft reset, CRC, and host-read control registers.
- `mmCNVC_CFG{2,3,4,5}_*`: converter/input-format controls, floating-point bias/scale controls, color-key registers, alpha LUT/de-alpha controls, pre-CSC coefficient registers, pre-degamma, and pre-realpha controls.
- `mmCNVC_CUR{2,3,4,5}_*`: cursor0 control, two cursor colors, and cursor floating-point scale/bias.
- `mmDSCL{2,3,4,5}_*`: scaler coefficient RAM access, scaler mode/taps/filter ratios/init values, black color, update/autocal/overscan timing, recout/MPC sizing, line-buffer format/memory controls, DSCL memory power controls/status, and output-buffer controls.
- `mmCM{2,3,4}_*` and partial `mmCM5_*`: color-management pipeline registers for control, post-CSC, gamut remap, bias, gamcor LUTs, blend-gamma LUTs, degamma/shaper LUTs, memory power controls, 3D LUTs, and test-debug index/data.
- `mmDC_PERFMON{13,14,15,16}_*`: per-block performance monitor counter control, state, current value, high/low counter, and interrupt/misc registers.

All complete block entries in this chunk use base index `2`. That is part of the generated register-address contract: code that expands these macros expects the offset and `_BASE_IDX` pair to identify the correct MMIO register space/address block.

## Control Flow

There is no runtime control flow. Compile-time behavior is plain macro substitution after the include guard opened earlier in the file.

The only structural flow is the generated ordering of address blocks:

1. Finish the DPP1 `CM1` block.
2. Emit DPP1 perfmon registers.
3. Emit DPP2 top/config/cursor/scaler/color/perfmon blocks.
4. Repeat the same DPP sequence for DPP3 and DPP4.
5. Begin the same sequence for DPP5, ending mid-color-management block.

The register offsets are mostly monotonically increasing within this chunk, from `mmCM1_CM_3DLUT_OUT_OFFSET_R` at `0x0f81` to `mmCM5_CM_BLNDGAM_RAMA_END_CNTL2_G` at `0x14ae`. Address-block comments provide hardware base addresses, but the macro values themselves are the generated offsets consumed by driver register tables.

## State And Invariants

- This chunk defines immutable compile-time constants; it does not allocate runtime state.
- Each register macro is expected to have a matching `_BASE_IDX` macro. In this chunk there are 1,211 register-offset macros and 1,210 `_BASE_IDX` macros because the final register's base-index line is just after the requested range.
- All complete `_BASE_IDX` values inside the range are `2`.
- DPP2, DPP3, and DPP4 are highly regular copies of the same logical blocks with different numeric offsets. DPP5 follows the same pattern until the line-range cutoff.
- CM blocks have dense LUT programming register sets. Index/data/control registers such as `CM_GAMCOR_LUT_INDEX`, `CM_GAMCOR_LUT_DATA`, `CM_BLNDGAM_LUT_INDEX`, `CM_SHAPER_LUT_INDEX`, `CM_3DLUT_INDEX`, and related RAM A/B region controls imply sequenced register programming by higher-level color-management code.
- DSCL blocks expose explicit update, autocal, line-buffer, and memory-power controls. Correct runtime programming likely depends on ordering and synchronization implemented outside this header.

## Dependencies

- The file-level include guard and SPDX/header context are outside this chunk.
- Downstream display code includes this header together with `dcn_3_0_0_sh_mask.h`; observed include sites include DCN30/302 DMUB, IRQ, clock-manager, GPIO, and resource code under `sources/linux/drivers/gpu/drm/amd/display/`.
- Register access is not defined here. Consumers normally pass these macros through AMD display register helper layers/macros that combine register offsets, base indices, shifts, and masks.
- The semantic meaning of individual bitfields is external to this file and comes from the matching generated shift/mask header plus hardware documentation.
- Similar macro names appear in adjacent ASIC offset headers such as DCN 2.x and DCN 3.0.1/3.0.2. Some offsets differ across generations, so this file is tied specifically to the DCN 3.0.0 register layout.

## Risks

- Because the file is generated-style hardware data, a wrong numeric offset or base index can compile cleanly while causing reads/writes to hit the wrong MMIO register at runtime.
- Repeated DPP block structure makes copy/paste or generator drift hard to spot by visual inspection, especially for dense CM LUT regions.
- The chunk begins and ends inside logical color-management blocks. A chunk-local review cannot prove the surrounding CM1 and CM5 register families are complete or paired correctly.
- Partial final pairing is visible: `mmCM5_CM_BLNDGAM_RAMA_END_CNTL2_G` is inside this chunk, while its `_BASE_IDX` is immediately after the chunk. Any validator that checks only this range would report an apparent missing pair that is resolved cross-chunk.
- Bitfield-level safety cannot be assessed from this offset header alone. Misuse risks such as programming LUT index/data registers out of order, toggling memory power before idle, or applying scaler updates at the wrong time live in the consuming driver code.

## Unresolved Cross-Chunk References

- The `CM1` block begins before line 5206; this chunk only includes its final 3D LUT output offsets and test-debug registers.
- The `_BASE_IDX` for `mmCM5_CM_BLNDGAM_RAMA_END_CNTL2_G` is on the next line after this chunk, and the rest of the DPP5 blend-gamma RAMA/RAMB region continues beyond line 7721.
- Earlier chunks contain DPP0/DPP1 top, CNVC, DSCL, and most CM1 definitions needed to compare all pipe instances.
- Later chunks are needed for the rest of DPP5 color management and any subsequent DCN blocks in this generated header.
- Runtime consumers, register table assembly, and field masks are outside this chunk, primarily in AMD display DCN30/302 code and the companion `dcn_3_0_0_sh_mask.h`.
