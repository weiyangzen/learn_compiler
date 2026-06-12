# Chunk Research: chunk_4993b0a134ad_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`
Line range: 10388-12978

## Scope

This chunk is a generated AMD DCN 3.0.2 register-offset header segment. It contains C preprocessor macros only: each hardware register has an `mm...` offset macro and, normally, a matching `mm..._BASE_IDX` macro naming the register aperture/base index used by AMDGPU display register helpers. There are no functions, structs, branches, or runtime statements in this chunk.

The line range starts in the tail of the `DP2` DisplayPort block at `mmDP2_DP_GSP11_CNTL`/`mmDP2_DP_GSP_EN_DB_STATUS`, then covers address blocks for DIO instance 3 through 5, DCIO/GPIO, DSC instance 0 through 4, DWB/writeback, MPC MPCC instance 0 through 4, all of `MPCC_OGAM0`, and the beginning of `MPCC_OGAM1`. It ends at `mmMPCC_OGAM1_MPCC_OGAM_RAMA_REGION_16_17`, before that macro's `_BASE_IDX` pair and before the rest of `MPCC_OGAM1`.

Within the requested lines there are 2407 `#define mm...` entries: 1204 register-offset defines and 1203 `_BASE_IDX` defines. The one visible unpaired register define is the final boundary macro, whose `_BASE_IDX` appears after line 12978.

## APIs And Register Families

The public interface of this chunk is the set of preprocessor symbols consumed by AMDGPU display code and register-list macros. Main families visible in this range:

- `DP2` tail: `mmDP2_DP_GSP11_CNTL` and `mmDP2_DP_GSP_EN_DB_STATUS`, continuing a DP generic stream packet/control family that began before the chunk.
- `VPG3`, `VPG4`, `VPG5`: video packet generator registers for generic packet access/data, GSP frame/immediate update control, generic status, memory power, ISRC access/data, and MPEG infoframe words.
- `AFMT3`, `AFMT4`, `AFMT5`: audio format and infoframe registers, including VBI/audio packet controls, audio info, IEC 60958 words, audio CRC, ramp controls, status, interrupt status, audio source control, and memory power.
- `DME3`, `DME4`: display micro-engine control and memory-control pairs. There is no `DME5` block in this line range.
- `DIG3`, `DIG4`, `DIG5`: digital front/back-end, HDMI, TMDS, test pattern, FIFO status, CRC, lane-enable, and force-disable registers.
- `DP3`, `DP4`, `DP5`: DisplayPort link, MSA, video stream, secondary data packet, MST, test/debug, PHY/link training, DSC, ALPM, GSP, and GSP double-buffer status registers.
- `DC` and `DCIO`: generic DCIO, GPIO mask/A/Y/en, PHY aux control, UNIPHY power-down, LVTMA power-down, AUX I2C power, and reset/status registers.
- `DSC_TOP0` through `DSC_TOP4`, `DSCCIF0` through `DSCCIF4`, and `DSCC0` through `DSCC4`: display stream compression top, client interface, encoder rate-control, PPS, slice, picture dimension, debug, and memory-power offsets.
- `DC_PERFMON19` through `DC_PERFMON24`: perf counter control/state/high/low registers associated with DSC and DWB blocks.
- `DWB`: display writeback top and DWB color-processing registers, including clock/enable/reset, mux, scaler status, HDR multiplier, gamut remap, degamma/OGAM LUT and region controls.
- `MPCC0` through `MPCC4`: multi-plane composition component top select, control, alpha/multiplier, background color, bottom gain, output size, status, and CRC registers.
- `MPCC_OGAM0` and start of `MPCC_OGAM1`: MPCC output-gamma LUT control/data plus RAM A/RAM B per-channel start, slope, base, end, offset, region tables, and gamut remap coefficient registers. `MPCC_OGAM1` continues past the chunk boundary.

## Control Flow

There is no direct control flow in the source text. The effective control flow happens at C preprocessing and compile time:

- `dcn302_resource.c` includes `dcn/dcn_3_0_2_offset.h` together with the matching `dcn_3_0_2_sh_mask.h`, so DCN 3.0.2 resource construction compiles with these ASIC-specific register numbers.
- Display component headers and C files use macros such as `SR`, `SRI`, `REG`, and block-specific register-list macros to concatenate logical register names into the `mm...` symbols defined here.
- Register helper code later uses the emitted offsets and base indexes to perform MMIO reads/writes through AMDGPU display register abstractions.

The only sequencing requirement inside the chunk is declarative consistency: related register offsets are listed by address block and instance, and most register macros must be immediately paired with the corresponding `_BASE_IDX` macro used by generated register tables.

## State And Data

The chunk encodes static hardware-address data:

- Base-index `2` dominates DIO/DCIO/DSC/DWB register groups in this range; base-index `3` is used by MPC/MPCC and MPCC OGAM blocks.
- Address-block comments record generated hardware blocks and base addresses. Examples include `dce_dc_dio_dig3_vpg_vpg_dispdec` at `0x160a0`, `dce_dc_dio_dp3_dispdec` at `0xc00`, `dce_dc_wb0_dispdec_dwbcp_dispdec` at `0x0`, and `dce_dc_mpc_mpcc_ogam1_dispdec` at `0x200`.
- Repeated instances preserve regular offset families: `DIG3`/`DIG4`/`DIG5` and `DP3`/`DP4`/`DP5` advance by instance ranges, DSC blocks repeat at base addresses `0x0`, `0x170`, `0x2e0`, `0x450`, and `0x5c0`, and MPCC instances repeat at `0x0`, `0x80`, `0x100`, `0x180`, and `0x200`.
- The DWB color pipeline data includes paired RAM A/RAM B region tables for degamma and OGAM, plus gamut remap coefficient registers. These are stateful hardware register definitions, but this header stores only numeric offsets.

## Dependencies

Visible and inferred dependencies include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`, which directly includes this offset header for DCN 3.0.2 resources.
- The matching shift/mask header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`, required by the same register-list machinery to address fields within these offsets.
- AMD display register-helper macros in `sources/linux/drivers/gpu/drm/amd/display/dc/`, especially `REG`, `SR`, and `SRI` patterns that expand logical register lists into these `mm...` and `mm..._BASE_IDX` names.
- Common DCN component register lists for DIO, AFMT, VPG, DSC, DWB, and MPC/MPCC components, which can reuse the same symbolic register names across ASIC versions while selecting offsets from this ASIC-specific header.
- Neighboring ASIC offset headers such as `dcn_3_0_0_offset.h`, `dcn_3_0_1_offset.h`, and `dcn_3_0_3_offset.h`, which expose related macro names with version-specific numeric offsets.

## Risks

- Offset and `_BASE_IDX` pairs must stay synchronized. A wrong base index can route an otherwise-correct offset through the wrong MMIO base aperture.
- Repeated instance blocks invite copy/paste or generator drift errors. A single misnumbered `DIG4`, `DP5`, `DSCC3`, or `MPCC4` macro can affect only one pipe/link/compressor/compositor instance and be hard to diagnose.
- The chunk includes partial address blocks at both boundaries. The leading `DP2` macros depend on context before line 10388, and the trailing `MPCC_OGAM1` region is incomplete in this chunk.
- `AFMT4` has an address-block comment but no visible `// base address:` comment in this range, unlike adjacent AFMT blocks. This may be intentional generator output, but consumers relying on comments for documentation would see an incomplete annotation.
- The DWB and MPCC OGAM register tables are dense color-pipeline programming surfaces. Incorrect offsets here risk visible color/HDR/gamma defects rather than simple feature-disable failures.
- These names are preprocessor APIs. Renaming or removing a macro can break register-list compilation even if no ordinary C symbol references it directly.

## Unresolved Cross-Chunk References

- The `DP2` address block starts before line 10388; this report sees only `DP2_DP_GSP11_CNTL` and `DP2_DP_GSP_EN_DB_STATUS`.
- The `MPCC_OGAM1` block continues after line 12978. The `_BASE_IDX` for `mmMPCC_OGAM1_MPCC_OGAM_RAMA_REGION_16_17` and all later RAM A/RAM B/gamut-remap entries are outside this chunk.
- Header guard opening, file-level provenance, and all earlier DCN 3.0.2 register blocks are outside this line range.
- Exact field semantics are not present in offset headers and must be resolved from `dcn_3_0_2_sh_mask.h`, component register-list definitions, hardware documentation, or generated register databases.
- Runtime behavior of reads/writes through `REG`, `SR`, `SRI`, and `dm_read_reg`/`dm_write_reg` helpers is outside this chunk.
