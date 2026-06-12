# Chunk Research: chunk_af474661c936_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`
Line range: 10197-12828

## Scope

This chunk is a generated AMD DCN 3.2.1 register offset header slice. It defines preprocessor constants for hardware register offsets and matching register-base selector macros. There are no functions, structs, enums, storage objects, or executable statements in this range.

The range contains 2,369 `#define` lines: 1,184 visible register offset macros and 1,185 visible `_BASE_IDX` macros. The count differs because the first line is a `_BASE_IDX` macro whose paired offset is immediately before the requested range. Most visible base-index values are `2`; the HPO top/stream-mapper and HPO HDMI stream encoder AFMT/DME/VPG macros use base index `3`.

The chunk starts in the tail of the `DIG4` HDMI/TMDS register block, continues through DIO AFMT/DME/VPG/AUX/I2C/misc blocks, global DCIO/GPIO/UNIPHY blocks, panel power sequencing, DSC0-DSC3 blocks, and HPO HDMI/DP stream encoder blocks. It ends inside the `VPG9` HPO DP stream encoder 3 VPG block.

## APIs And Data Defined

The exported API is a set of macros named in the generated register convention:

- `reg<REGISTER>`: register offset within the relevant ASIC register base segment.
- `reg<REGISTER>_BASE_IDX`: base-index selector paired with the offset.

Major register families in this chunk:

- Partial `DIG4` tail: HDMI ACR status, AFMT control, digital back-end enable/control, TMDS control characters, sync/DC balance, generated TMDS control, DIG version, and force-disable registers.
- `AFMT0` through `AFMT4`: audio formatter offsets for VBI packets, audio packets/info, IEC 60958 channel-status words, audio CRC, ramp controls, status, infoframe control, interrupt status, audio source selection, and memory power.
- `DME0` through `DME4` and `VPG0` through `VPG4`: metadata engine control/memory control and generic/video packet generator access, data, frame/immediate update, status, memory power, ISRC, and MPEG info registers.
- `DP_AUX0` through `DP_AUX4`: AUX control, software control/status/data, LS status/data, DPHY TX/RX controls and status, GTC sync control/error/status, and AUX PHY wake control.
- DIO I2C and DIO misc: DC I2C control/arbitration/interrupt/status, DDC1-DDC5 speed/setup/status, transaction/data/read-request registers, DIO scratch registers, ALPM wake interrupt, memory power control/status, and DIO test/debug controls.
- DCIO and DCIO chip GPIO: DCIO clock/link/xbar controls for UNIPHYA-E, write-command delay, pattern generation, backlight PWM frame-start display select, genlock/swaplock pads, soft reset, GPIO generic/DDC/HPD/GENLK/PWRSEQ/AUX controls, drive strength, pullups, RX enable, PHY AUX control, and AUX/I2C pad power status.
- `DCIO_UNIPHY0` through `DCIO_UNIPHY4`: repeated `UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` offset ranges for each UNIPHY instance.
- `PWRSEQ0`: panel/power-sequencing GPIO enable/control/mask and backlight/PWM control/status/state-machine register offsets.
- `DSCC0` through `DSCC3`, `DSCCIF0` through `DSCCIF3`, and `DSC_TOP0` through `DSC_TOP3`: DSC configuration/status/interrupt, PPS configuration 0-22, memory power, squared-error and max-absolute-error counters, rate buffer fullness, test/debug data, DSC interface config, and top-level DSC control/debug offsets.
- HPO top and mapper: HPO top clock/hardware control and DP stream mapper control registers.
- HPO HDMI stream encoder 0: `AFMT5`, `DME5`, and `VPG5` offsets using base index `3`.
- HPO DP stream encoders 0-3: `DP_STREAM_ENC0` through `DP_STREAM_ENC3` clock/input/audio/ramp FIFO/spare offsets; `APG0` through `APG3` audio packet generator control, packet, CRC, status, memory power, and spare offsets; `DME6` through `DME9`; `VPG6` through the visible part of `VPG9`; and `DP_SYM32_ENC0` through `DP_SYM32_ENC2` symbol encoder offsets for video FIFO, MSA, pixel format, SDP/GSP controls, audio/metadata packets, VBID, stream/panel replay, CRC, memory power, and spare.

## Control Flow

There is no runtime control flow and no preprocessor conditional flow inside this chunk. The ordering is generated register-map order:

1. Finish the already-open `DIG4` block.
2. Define repeated DIO AFMT, DME, VPG, AUX, I2C, and misc blocks.
3. Define global DCIO, GPIO/chip, UNIPHY, and PWRSEQ register blocks.
4. Define repeated DSC instance blocks.
5. Define HPO top, stream mapper, HDMI stream encoder, and DP stream encoder blocks.
6. Stop inside the HPO DP stream encoder 3 VPG block.

Runtime sequencing is entirely in consumers that include this header and select which DCN 3.2.1 register instance to program.

## State And Data Effects

This chunk declares no storage and has no direct side effects. It does not read or write MMIO by itself.

The constants indirectly affect hardware state when AMDGPU display code passes them to register access helpers. Incorrect values in this chunk could misdirect:

- HDMI/TMDS and AFMT audio/infoframe programming for DIG and HPO HDMI paths.
- AUX/I2C/DDC transactions and AUX PHY wake/status handling.
- GPIO, HPD, panel power, backlight/PWM, genlock/swaplock, and global DCIO reset/link routing.
- UNIPHY macro control access across five physical-output instances.
- DSC configuration, PPS programming, error counters, and memory power.
- HPO DP stream encoder, audio packet generator, metadata engine, video packet generator, and 32-symbol DP encoder programming.

Because these are offsets only, bit semantics depend on the matching shift/mask header and on consumer-side register access wrappers.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h` provides companion field masks and shifts for the registers whose offsets are named here.
- AMDGPU DC register helpers depend on the paired `reg...` and `reg..._BASE_IDX` macros to build SOC15-style register addresses.
- SOC/IP base definitions outside this file interpret base index `2` versus `3`; this chunk only supplies per-register offsets and base selectors.
- Driver code in DCN DIO, GPIO, link, DSC, HPO, audio, packet-generation, and resource paths selects these macros by hardware instance.
- The source appears generated from an AMD hardware register database. Local source alone cannot validate that a visible offset matches silicon documentation or access type.

## Risks And Invariants

- Boundary risk: line 10197 defines `regDIG4_HDMI_ACR_48_0_BASE_IDX`, but the paired `regDIG4_HDMI_ACR_48_0` offset is before this chunk.
- Boundary risk: line 12828 ends after `regVPG9_VPG_ISRC1_2_DATA_BASE_IDX`; later `VPG9` registers and the following `DP_SYM32_ENC3` block are outside this range.
- Most `_BASE_IDX` values are `2`, but HPO top/mapper and HPO HDMI encoder `AFMT5`/`DME5`/`VPG5` use `3`. Treating the chunk as one uniform base-index region would be wrong.
- The one-to-one pairing between offset and `_BASE_IDX` macros is a generated-header invariant. This chunk has one extra visible base-index macro because a pair crosses the start boundary.
- Repeated instance blocks are highly regular but not interchangeable. `AFMT0-4`, `VPG0-4`, `DP_AUX0-4`, `DSCC0-3`, `DCIO_UNIPHY0-4`, and HPO encoder instances differ mainly by encoded instance number and offset stride.
- DCIO/GPIO/PWRSEQ registers are global or board-facing controls. Wrong offsets can affect multiple display links, HPD/DDC behavior, panel power, or backlight behavior.
- HPO and DSC offsets are tied to high-bandwidth display paths. Mismatched offset/mask pairs can produce link bring-up failures, malformed secondary data/audio packets, bad DSC PPS programming, or corrupted status reads.
- Macro names live in the C preprocessor namespace. Including incompatible ASIC-family offset headers in the same translation unit risks duplicate definitions or wrong register maps.

## Unresolved Cross-Chunk References

- The earlier part of the `DIG4` block, including `regDIG4_HDMI_ACR_48_0`, is before line 10197.
- The rest of `VPG9`, beginning with `regVPG9_VPG_MPEG_INFO0`, follows line 12828, as does the `dce_dc_hpo_dp_sym32_enc3_dispdec` block.
- File-level license, include guard, earlier register families, later register families, and final `#endif` are outside this chunk.
- Field-level access semantics require `dcn_3_2_1_sh_mask.h`; this offset chunk cannot identify read-only/status bits, write-one-clear bits, reserved fields, or legal enumerations.
- Actual programming sequences, locking, delays, polling, and ASIC feature selection live in AMDGPU display consumer code and hardware documentation, not in this macro-only header slice.
