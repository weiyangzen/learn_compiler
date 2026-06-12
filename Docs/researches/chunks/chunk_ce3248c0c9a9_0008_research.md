# Chunk Research: chunk_ce3248c0c9a9_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`
Line range: 17569-20007

## Scope

This chunk is a middle slice of a generated AMD DCN 2.0.1 register shift/mask header. It contains only preprocessor definitions for register fields: `*_SHIFT` bit positions and `*_MASK` bit masks. There are no C functions, structs, declarations with storage, or executable statements.

The range starts inside the `DIG0_TMDS_CTL2_3_GEN_CNTL` field list, at `TMDS_CTL3_PATTERN_OUT_EN__SHIFT`, and ends inside the first half of `DC_GPIO_HPD_A`, after the HPD1-HPD4 shift definitions. The missing start and end of those two register groups are cross-chunk dependencies.

## APIs And Data Defined

The visible API is the macro namespace consumed by AMD display register helper tables. Each macro follows:

- `<REGISTER>__<FIELD>__SHIFT` for the field lsb position.
- `<REGISTER>__<FIELD>_MASK` for the full 32-bit field mask.

The chunk covers these functional register families:

- Tail of `DIG0` encoder macros: TMDS control bits, DIG version/lane enable, AFMT audio clock control, AFMT VBI generic update bits, and HDMI generic packet immediate-send bits.
- Complete `DP0` DIO DisplayPort field families for link state, pixel format, MSA fields, stream enable/status, steering FIFO overflow, DPHY training/scrambling/CRC, secondary-data packet controls, MST/MSE slot-allocation controls, DSC enable, metadata transmission, DB control, and bytes-per-pixel.
- Complete `DIG1` stream encoder field families for front-end and back-end DIG control, output CRC, test/random patterns, FIFO status, HDMI metadata/generic/audio/ACR/infoframe controls, AFMT/IEC60958/audio/ISRC/MPEG/generic-header registers, TMDS pattern and control generation, DIG lane enable, and AFMT VBI generic update bits.
- Complete `DP1` DisplayPort field families mirroring the `DP0` groups, with an extra `DP1_DP_DPHY_BS_SR_SWAP_CNTL` group visible.
- DCIO and chip-level GPIO groups: `DC_GENERICA`, `UNIPHYA_*`, `UNIPHYB_*`, `DC_PINSTRAPS`, `DCIO_CLOCK_CNTL`, `DC_GPIO_DDC1_*`, `DC_GPIO_DDC2_*`, `DC_GPIO_HPD_MASK`, and the beginning of `DC_GPIO_HPD_A`.

These macros are not invoked directly in this header. They become compile-time constants for register table initialization through macros such as `SE_COMMON_MASK_SH_LIST_DCN20`, `LINK_ENCODER_MASK_SH_LIST_DCN20`, `DDC_MASK_SH_LIST_COMMON`, and GPIO translation code.

## Control Flow

There is no runtime control flow in this range. Runtime behavior appears when other files include this header and use the generated constants with register-helper macros:

- `dcn201_resource.c` includes this header and builds stream encoder, link encoder, AUX/DDC/HPD, audio, DIO, and other block-specific register shift/mask tables.
- Stream encoder code uses the DIG/HDMI/AFMT/TMDS/DP field constants through `REG_SET`, `REG_UPDATE`, `REG_UPDATE_N`, and `REG_WAIT`-style helpers to program audio/video infoframes, DP secondary packets, link enablement, timing metadata, DSC, and test patterns.
- Link encoder and DIO construction use the UNIPHY and DIO/DCIO fields to configure physical link routing, lane inversion, xbar source selection, and display I/O clock or light-sleep behavior.
- DDC/GPIO/HPD paths use the DDC and HPD field constants to map logical connector operations to bit masks for AUX/DDC pad mode, pull-down enable, receive status, and hot-plug detect pins.

Thus the chunk is compile-time input to hardware access paths, not a self-contained control-flow unit.

## State And Data Effects

The macros themselves create no storage and mutate no state. Their effects are indirect and hardware-facing:

- `_SHIFT` and `_MASK` values determine which bits register helper code reads, writes, clears, polls, or acknowledges in memory-mapped display registers.
- DP/DIG/HDMI/AFMT fields control display stream state, audio packet generation, generic packet update/send scheduling, CRC/test modes, DP training symbols, scrambling, MST/MSE slot allocation, DSC packetization, and metadata transmission.
- UNIPHY and DCIO fields affect physical-link enablement, lane muxing, lane inversion, pixel-valid reset behavior, pinstrap interpretation, and display I/O clock gating.
- DDC and HPD fields affect connector side effects: I2C/AUX pad mode, pull-down settings, receive bits, and hot-plug detect masking/status.

Correctness depends on exact pairing between each visible field's shift and mask, and on matching register offsets from `dcn_2_0_1_offset.h`.

## Dependencies

- The sibling offset header `dcn_2_0_1_offset.h` provides the `mm...` register addresses and base-index macros that pair with these field definitions.
- DCN201 resource, clock, and IRQ code include this header directly: `dcn201_resource.c`, `dcn201_clk_mgr.c`, and `irq_service_dcn201.c`.
- Display helper macros in `reg_helper.h` and block headers expand symbolic field names into the `__SHIFT` and `_MASK` macros in this file.
- DDC and GPIO translation paths depend on specific DC GPIO names from this chunk, notably `DC_GPIO_DDC1_MASK`, `DC_GPIO_DDC2_MASK`, `DC_GPIO_HPD_MASK`, and `DC_GPIO_HPD_A`.
- Similar ASIC-generation headers under `include/asic_reg/dcn/` and `include/asic_reg/dpcs/` provide comparable field layouts for other DCN/DPCS versions; those are useful for validation but are not substitutes for this chip-specific header.

## Risks And Invariants

- This is generated hardware-definition data. Manual edits are high risk because a one-bit shift or mask error can silently program the wrong hardware field.
- The chunk boundaries are not semantic boundaries. The `DIG0_TMDS_CTL2_3_GEN_CNTL` group begins before line 17569, and `DC_GPIO_HPD_A` continues after line 20007.
- The `_SHIFT` and `_MASK` definitions for a field must stay consistent. A matching name with a mismatched bit position can pass compilation while causing incorrect read-modify-write behavior.
- Multi-instance register families must stay instance-aligned. `DIG0`/`DP0` and `DIG1`/`DP1` field layouts are expected to mirror each other where the hardware block is replicated.
- Several fields are status or pending bits, such as generic packet pending, stream status, FIFO overflow, CRC status, and training status. Treating status bits as ordinary writable controls in consumers can cause lost events or ineffective polling.
- GPIO and HPD fields affect connector detection and DDC/AUX operation. Incorrect masks can break display hotplug, EDID reads, or AUX communication.
- Numeric constants use a trailing `L`. Formatting or regeneration must preserve integer-width assumptions expected by the Linux C build and register helper macros.

## Unresolved Cross-Chunk References

- The full `DIG0_TMDS_CTL2_3_GEN_CNTL` shift list begins before this chunk, so the complete TMDS CTL2/CTL3 field map requires the previous chunk.
- The rest of `DC_GPIO_HPD_A`, plus subsequent `DC_GPIO_HPD_EN` and related HPD groups, are after line 20007.
- The include guard, file-level provenance, and other address blocks are outside this range.
- The matching register offsets in `dcn_2_0_1_offset.h` are outside this chunk and must be checked to confirm register-address pairings.
- The actual register programming logic is in display core/resource/link/stream/GPIO files, not in this header.
- Any generator or source database used to produce these masks is not visible here, so field semantics are inferred from names and consumer patterns.
