# Chunk Research: chunk_6fb4915d50e1_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`
Line range: 10233-12827

## Scope

This chunk is a middle slice of the generated DCN 3.1.5 register-offset header. It is data-only C preprocessor content: no functions, structs, enums, inline helpers, or executable statements are defined here.

The range starts inside `dce_dc_dio_dig2_dispdec`, at the companion `regDIG2_HDMI_ACR_32_1_BASE_IDX` macro for an offset defined on the previous source line. It then covers DIO DisplayPort/DIG encoder blocks, AFMT/DME/VPG packet blocks, AUX/I2C/GPIO-style DIO blocks, DCIO/UNIPHY PHY blocks, power sequencer blocks, DSC encoder blocks, and the beginning of HPO HDMI stream encoder 0. It ends after the first macro pair in `dce_dc_hpo_hdmi_stream_enc0_vpg_vpg_dispdec`, before the rest of the `regVPG5_*` VPG register group.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named with the `reg` prefix.
- Offset macros such as `regDP3_DP_LINK_CNTL`, `regDIG3_DIG_FE_CNTL`, `regDCIO_UNIPHY0_UNIPHY_PLL_FBDIV`, and `regDSCC0_DSCC_CONTROL` provide register offset values.
- Companion macros ending in `_BASE_IDX` select the base segment used by display register-address macros.
- The requested range contains 2,379 `reg*` defines: 1,189 offset macros and 1,190 visible `_BASE_IDX` macros. The one extra `_BASE_IDX` is expected because line 10233 is the base-index partner for `regDIG2_HDMI_ACR_32_1`, whose offset is on line 10232 outside the chunk.
- Most macros in this chunk use base index `2`; the 36 HPO HDMI/AFMT/DME/VPG macros at the end use base index `3`.

Major visible register families:

- `regDIG2_*` tail: HDMI ACR/status, AFMT control, digital backend enable/control, TMDS control/generation, version, and force-disable macros for DIG2.
- `regDP3_*` and `regDP4_*`: DisplayPort link, pixel format, MSA/colorimetry/timing, video stream control, DPHY training/scrambling/CRC, secondary-data packet/audio timing, MSE/MST, MSO, DSC control, debug/audio/HDCP/FEC/status blocks.
- `regDIG3_*` and `regDIG4_*`: frontend/backend DIG control, HDMI audio/infoframe/generic-packet/ACR/TMDS controls, HDCP/authentication, link-training, key/debug, and force-disable/version registers.
- `regAFMT0_*` through `regAFMT5_*`: audio format packet controls, audio info, IEC 60958 channel status, audio CRC/ramp/status/source controls, infoframe controls, and memory power controls.
- `regDME0_*` through `regDME5_*`: data-mapping engine control and memory-control registers.
- `regVPG0_*` through `regVPG5_*`: video packet generator generic-packet access/data, frame-update/immediate-update controls, status, memory power, ISRC access/data, and MPEG info registers. `VPG5` is only partially present.
- `regAUX0_*` through `regAUX4_*`: AUX control, arbitration, software/hardware data and reply registers, defer/status/interrupt/update/retry controls, and DPHY/TX controls.
- `regDCI2C_*`, `regDCIO_*`, `regDIO_*`, `regAUXI2C_*`, and related DIO/DCIO macros: I2C arbitration, setup/speed, masks, GPIO masks/polarity/enable/data, HPD/AUX masks, DCIO scratch, PHY AUX controls, and PHY clock/status controls.
- `regDCIO_UNIPHY0_*` through `regDCIO_UNIPHY4_*`: repeated UNIPHY link, power, PLL, lane, training, test, TX control/status, spare, and debug registers.
- `regPWRSEQ0_*` and `regPWRSEQ1_*`: panel power sequencer control, timing, debug, backlight, status, and memory-power registers.
- `regDSCC0_*` through `regDSCC2_*`, `regDSCCIF*_*`, and `regDSC_TOP*_*`: DSC compressor control, picture parameters, RC/PPS configuration, memory power, error counters, rate buffer fullness, DSCCIF config, and top/debug controls.
- `regDC_PERFMON20_*` through `regDC_PERFMON22_*` and neighboring perfmon blocks: repeated counter control, state, current value, high/low counter, and perfmon control registers.
- `regHPO_TOP_*` and `regDP_STREAM_MAPPER_CONTROL*`: HPO clock/hardware control and stream-mapper controls.

## Control Flow

There is no runtime control flow in this chunk. The macros affect execution only when included by DCN 3.1.5 implementation files and expanded into register tables or MMIO helper calls.

The typical consuming flow is:

1. A DCN 3.1.5 source file includes `dcn_3_1_5_offset.h` plus the matching shift/mask header.
2. Register-list macros paste a symbolic register name into `reg<name>` and `reg<name>_BASE_IDX`.
3. Address helpers combine `DCE_BASE.instance[0].segment[...]` or `BASE(...)` with the offset macro.
4. The computed address is stored in a hardware register table or used by read/write/update helpers.

Because of that flow, a wrong macro in this chunk can redirect display initialization or runtime programming to the wrong MMIO register even though this file contains no executable code itself.

## State And Data Effects

- This chunk has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used to derive hardware MMIO addresses.
- Consuming code may use these addresses to configure DP/HDMI stream encoders, audio/infoframe packets, AUX/I2C transactions, GPIO/HPD routing, PHY/UNIPHY lanes and PLLs, panel power sequencing, DSC compression, HPO stream mapping, and DC performance counters.
- `_BASE_IDX` values are semantically part of the address. The same offset with the wrong base index can target a different register aperture.
- Repeated instance blocks encode hardware topology by naming convention and base address: DP/DIG instances 3 and 4, AFMT/DME/VPG instances 0-5, AUX instances 0-4, UNIPHY instances 0-4, PWRSEQ instances 0-1, and DSC instances 0-2.

## Dependencies

- Direct include users in this tree include:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_factory_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_translate_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`
- Field-level interpretation depends on the matching generated mask/shift header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`.
- Absolute address construction depends on generated base segment definitions such as `DCE_BASE__INST0_SEG*`, `BASE(...)`, and `DCE_BASE.instance[0].segment[...]`.
- Runtime access depends on AMD display MMIO helpers such as `dm_read_reg_func`, `dm_write_reg_func`, `generic_reg_update_ex`, and local register-table initialization macros.
- Neighbor offset headers such as `dcn_3_1_4_offset.h`, `dcn_3_2_0_offset.h`, and other DCN variants provide related maps, but this file remains the ASIC-specific contract for DCN 3.1.5.

## Risks And Invariants

- Numeric offsets and `_BASE_IDX` values must match the generated ASIC register map exactly. Small edits can compile cleanly while breaking hardware programming.
- Macro names are part of a token-pasting API. Renaming, changing instance numbers, or changing suffix order can break consumers that never mention the full macro name literally.
- Offset/base-index pairing is an invariant, but this chunk intentionally begins and ends at partial block boundaries. Chunk-local pairing checks must account for the missing preceding `regDIG2_HDMI_ACR_32_1` line and the later `regVPG5_*` lines.
- Repeated blocks must remain instance-correct. For example, DP3/DIG3 use base address `0xc00`, DP4/DIG4 use `0x1000`, AFMT/DME/VPG blocks are strided by encoder instance, and UNIPHY blocks are strided from base addresses `0x0` through `0xd80`.
- Base index changes are as risky as offset changes. The transition near the end from base index `2` to HPO base index `3` is deliberate and should not be normalized away.
- Gaps in numeric offsets, duplicate-looking patterns, and repeated perfmon/control shapes are expected in generated hardware headers and should not be treated as dead code or accidental duplication without checking the source register database.

## Unresolved Cross-Chunk References

- The source line before this chunk defines `regDIG2_HDMI_ACR_32_1`; only its `_BASE_IDX` partner appears here.
- The rest of the `dce_dc_hpo_hdmi_stream_enc0_vpg_vpg_dispdec` block after line 12827 defines the remaining `regVPG5_*` packet/status/memory/ISRC/MPEG macros.
- The next address blocks after this chunk introduce HPO DP stream encoder and APG registers, which are needed to understand the full HPO stream-encoder path.
- Field meanings, bit masks, and legal values are outside this chunk in the matching `dcn_3_1_5_sh_mask.h` header and hardware register documentation.
- The generator/source database that explains address gaps, instance counts, and base-index selection is not visible in this chunk.
- The runtime code paths that program these registers are outside this range, primarily in DCN 3.1.5 resource, IRQ, GPIO, DMUB, DIO/DCIO, AUX, link encoder, DSC, HPO, and audio/packet code.
