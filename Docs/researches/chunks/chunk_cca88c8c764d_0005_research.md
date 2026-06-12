# Chunk Research: chunk_cca88c8c764d_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`
Line range: 10144-12733

## Scope

This chunk is a generated AMD DCN 4.1.0 register-offset header slice. It is not executable C; its API surface is the collection of preprocessor symbols mapping named display-engine registers to numeric offsets plus paired `_BASE_IDX` constants.

The range starts in the middle of the `dcn_dcec_dio_dp2_dispdec` register block: the visible first line is only `regDP2_DP_VID_N_BASE_IDX`, while the corresponding `regDP2_DP_VID_N` offset and earlier DP2 registers are in the previous chunk. It then covers complete blocks for DIO `DIG2`/`DP3`/`DIG3`, AFMT, DME, VPG, DOUT I2C, DIO misc, DIG stream mapper, DCIO, UNIPHY, PWRSEQ, DSC, DCOH PHY mux/AUX/HPD, and HPO top. It ends after `regDP_STREAM_MAPPER_CONTROL1` in the `dcn_dcec_hpo_dp_stream_mapper_dispdec` block, leaving the rest of that block to the next chunk.

## APIs And Data Contracts

- Each register has the generated contract `#define reg<name> <offset>` followed by `#define reg<name>_BASE_IDX <base_index>`. This chunk contains 2380 visible `#define` lines: 1190 register offsets and 1190 `_BASE_IDX` definitions.
- The dominant base index is `2`, used by DIO, DCIO, DCOH, PWRSEQ, DSC, AUX, and HPD registers. The HPO registers at the end use base index `3`, visible in `regHPO_TOP_*_BASE_IDX` and `regDP_STREAM_MAPPER_CONTROL*_BASE_IDX`.
- Address-block comments are part of the generated register-map metadata. They associate a family of symbols with a hardware block name and a block base address, for example `dcn_dcec_dio_dig2_dispdec` at base `0x920`, `dcn_dcec_dcio_dcio_uniphy1_dispdec` at base `0x360`, and `dcn_dcec_dcoh_dp_aux3_dispdec` at base `0x150`.
- Consumer code generally includes this file through ASIC-specific register lists and uses these symbols as compile-time constants for MMIO register tables, register access macros, and per-engine address translation. The field definitions and masks are not present in this offset header.
- Repeated instance families expose a stable naming pattern: `DP2`/`DP3`, `DIG2`/`DIG3`, `AFMT0`-`AFMT3`, `DME0`-`DME3`, `VPG0`-`VPG3`, `DCIO_UNIPHY0`-`DCIO_UNIPHY3`, `DSCC0`-`DSCC3`, `DSCCIF0`-`DSCCIF3`, `DSC_TOP0`-`DSC_TOP3`, `DP_AUX0`-`DP_AUX3`, and `HPD0`-`HPD3`.

## Control Flow And Structure

There is no runtime control flow in this chunk. The effective structure is generated, ordered register data:

- Lines 10144-10312 finish the visible tail of `DP2`, covering DP video M/N timing, framing, DPHY training/test/CRC/fast-training, transfer-unit controls, secondary-data and audio packet registers, MST/MSE registers, MSO, GSP, ALPM, symbol counters, and panel replay control.
- Lines 10315-10742 define full `DIG2`, `DP3`, and `DIG3` DIO encoder blocks. `DIG2` and `DIG3` include front-end controls, test/CRC/FIFO, HDMI packet/control/status/audio/ACR/infoframe/generic-packet, HDCP, TMDS, and DIG version registers. `DP3` mirrors the DP link/video/DPHY/secondary/MSE/MSO/ALPM/counter/panel-replay pattern visible for `DP2`.
- Lines 10745-11054 enumerate per-DIG AFMT, DME, and VPG blocks for instances 0-3. AFMT includes audio/infoframe/sample and memory power registers; DME has control and memory control; VPG has generic, GSP, SPD, VSC, HDR metadata, and MPEG packet registers.
- Lines 11057-11191 cover DIO support blocks: an empty visible `hdcp1kp` address block marker, DOUT I2C control/status/data/timing/interrupt registers, DIO misc status/scratch/BIST/interrupt registers, and DIG stream mapper controls for `DIG0`-`DIG6`.
- Lines 11195-11865 define DCIO and DCIO chip/pad/PHY-related registers, then four UNIPHY reserved-control arrays of 58 registers each for UNIPHY0-3.
- Lines 11869-11902 define PWRSEQ and panel backlight/GPIO-related offsets.
- Lines 11905-12478 define DSC compressor blocks for instances 0-3. Each instance includes 60 `DSCCn_*` offsets, one `DSCCIFn_DSCCIF_CONFIG0`, and five `DSC_TOPn_*` offsets.
- Lines 12481-12718 define DCOH top, PHY mux, DisplayPort AUX, and HPD blocks. The AUX blocks repeat 16 registers per instance, while HPD blocks repeat five registers per instance.
- Lines 12721-12733 begin HPO register coverage with top clock/hardware controls and the first two DP stream mapper controls.

## State And Invariants

- This header stores no mutable state. Hardware state is represented indirectly by the registers named here; writes and reads occur in consumers outside this chunk.
- Register definitions are intended to be paired: every complete visible offset has a same-name `_BASE_IDX` on the following line. The exception is the first visible line, which is a `_BASE_IDX` whose offset partner is just before the chunk boundary.
- Within repeated blocks, offsets are mostly contiguous but not gap-free. Examples include DP gaps around secondary-data and ALPM registers, AUX gaps before `AUX_PHY_WAKE_*`, and DCOH/PHY mux spacing. Consumers must use the explicit constants rather than deriving offsets by incrementing.
- Instance spacing is visible but should be treated as generated data, not an algorithmic promise: DP2 starts at offsets around `0x2366` in the previous chunk and continues here through `0x23cb`; DP3 spans `0x248a`-`0x24ef`; DIG2 spans `0x22db`-`0x2339`; DIG3 spans `0x23ff`-`0x245d`.
- Several families encode reserved or placeholder hardware addresses, especially `DCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`. Despite the reserved names, these are still exported offsets and may be required by generated tables or low-level PHY handling.
- Base-address comments and `_BASE_IDX` constants must remain consistent with the generated ASIC map. Changing either without regenerating the rest of the register headers risks misaddressing MMIO.

## Dependencies

- This file depends on AMD's generated DCN 4.1.0 ASIC register database. It is paired with other generated headers for shifts, masks, and register field definitions under the same `asic_reg/dcn` include tree.
- Linux AMDGPU Display Core code depends on these register names being stable across include tables and macros. The offsets are architecture-specific and must match the DCN 4.1.0 hardware register layout.
- The register families depend conceptually on DisplayPort, HDMI, DSC, HPD, AUX, PHY mux, power sequencing, and DCIO hardware blocks. The operational sequencing for programming these registers is implemented elsewhere.
- Cross-version neighbors such as `dcn_4_2_0_offset.h` contain similar names and patterns, but values and block coverage are ASIC-specific. Consumers should include the correct versioned header rather than sharing constants across DCN revisions.

## Risks

- Chunk-boundary risk: the range begins with a dangling `_BASE_IDX` for `regDP2_DP_VID_N`; any chunk-local parser that expects offset/base pairs to start on an offset line will report a false mismatch.
- Chunk-boundary risk: the range ends inside `dcn_dcec_hpo_dp_stream_mapper_dispdec` after `regDP_STREAM_MAPPER_CONTROL1`; later controls in that block are outside this report.
- Generated-header risk: manual edits to offsets, `_BASE_IDX` values, or address-block comments can silently break MMIO register access. These constants should be regenerated from the authoritative register database.
- Pairing risk: code generators or validators should account for paired definitions and avoid treating `_BASE_IDX` symbols as independent registers.
- Derivation risk: repeated instance layouts look regular, but gaps and per-block base indexes make arithmetic derivation unsafe without validating against the explicit definitions.
- Reserved-register risk: names containing `RESERVED` are still part of the exported register namespace. Removing them because they appear unused can break table shape assumptions or hardware bring-up/debug paths.
- Version-drift risk: nearby DCN versions expose similar symbol names, so accidental include-path mixing can compile while targeting wrong offsets.

## Unresolved Cross-Chunk References

- The beginning of `dcn_dcec_dio_dp2_dispdec`, including `regDP2_DP_LINK_CNTL` through `regDP2_DP_VID_N`, is before line 10144 and must be researched in the previous chunk.
- The rest of `dcn_dcec_hpo_dp_stream_mapper_dispdec`, including controls after `regDP_STREAM_MAPPER_CONTROL1`, starts after line 12733 and belongs to the next chunk.
- Any shift/mask definitions for these offsets are not visible here; they should be researched in the corresponding DCN 4.1.0 mask/shift headers.
- Runtime users that program these registers, including link encoder, AUX, HPD, DSC, DCIO, and power-sequencing code, are outside this header slice.
- The generated source database and scripts that produced this header are not visible in the chunk, so provenance and regeneration rules remain cross-file concerns.
