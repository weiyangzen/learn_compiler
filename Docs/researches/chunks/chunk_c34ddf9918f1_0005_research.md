# Chunk Research: chunk_c34ddf9918f1_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`
Line range: 10198-12830

## Scope

This chunk is a generated AMD DCN 3.2.0 register-offset header slice. It contains preprocessor `#define` constants for display controller register addresses and their `_BASE_IDX` selectors. There are no C functions, structs, variables, or executable statements in the requested range.

The range starts inside the `dcn_dc_dio_dig4_dispdec` address block, at the `_BASE_IDX` companion for `regDIG4_HDMI_ACR_48_0`, and continues through DIO, DCIO, PWRSEQ, DSC, and HPO display blocks. It ends at the first `_BASE_IDX` companion in the `dcn_dc_hpo_dp_stream_enc3_vpg_vpg_dispdec` block, so both range boundaries are partial address-block cuts.

Within the requested lines there are 2,369 `#define` lines: 1,184 register-address macros and 1,185 `_BASE_IDX` macros. Most `_BASE_IDX` values are `2`; the HPO top, HPO stream-mapper, HPO HDMI, and HPO DP stream-encoder families use base index `3`.

## APIs And Data Defined

- `regDIG4_*` tail macros for HDMI ACR/status, AFMT linkage, DIG back-end control, TMDS control/status/pattern generation, DIG version, and forced DIG disable.
- `regAFMT0_*` through `regAFMT4_*` audio-formatter blocks for VBI/audio packet controls, HDMI/IEC 60958 channel-status registers, ramp controls, audio CRC, status, infoframe control, audio source control, and AFMT memory power.
- `regDME4_*` through `regDME8_*` and the first `regDME9_*` block for DME control and memory-control offsets.
- `regVPG4_*` through `regVPG8_*` plus the first `regVPG9_VPG_GENERIC_PACKET_ACCESS_CTRL` pair for generic packet access, generic packet data, GSP frame/immediate update, generic status, memory power, ISRC packet data, and MPEG info registers.
- `regDP_AUX0_*` through `regDP_AUX4_*` AUX-channel blocks for AUX control, software control/status/data, line-status data, DPHY TX/RX control/status, GTC sync controls/status, and PHY wake control.
- `regDC_I2C_*` DOUT I2C controller macros for arbitration, interrupts, software status, DDC hardware status, DDC speed/setup, transactions, data, EDID detect, and read-request interrupt.
- `regDIO_*` DIO miscellaneous scratch, ALPM wake interrupt, memory power, clock/power controls, DIG reset, HDMI RX status timing, and link-control macros.
- `regDCIO_*`, `regDC_GPIO_*`, `regUNIPHY*`, `regPHY_AUX_CNTL`, and `regAUXI2C_PAD_ALL_PWR_OK` macros for DCIO clocks/generic registers, channel crossbars, pin straps, GPIO/DDC/HPD/Genlock pads, AUX/I2C pad controls, and UNIPHY macro reserved registers for PHY instances 0-4.
- `regDC_GPIO_PWRSEQ_*`, `regPANEL_PWRSEQ_*`, `regBL_PWM_*`, and `regPWRSEQ_SPARE` panel power-sequencing and backlight PWM offsets.
- `regDSCC0_*` through `regDSCC3_*`, `regDSCCIF0_*` through `regDSCCIF3_*`, and `regDSC_TOP0_*` through `regDSC_TOP3_*` display stream compression blocks for DSC configuration, PPS programming, status/interrupt, memory power, error counters, rate-buffer fullness, debug registers, DSCCIF config, and top-level DSC control/debug.
- `regHPO_TOP_*`, `regDP_STREAM_MAPPER_*`, `regAFMT5_*`, `regDP_STREAM_ENC0_*` through `regDP_STREAM_ENC3_*`, `regAPG0_*` through `regAPG3_*`, and `regDP_SYM32_ENC0_*` through `regDP_SYM32_ENC2_*` HPO display macros for clocks, stream mapping, HDMI/HPO audio formatter, DP stream encoder control, APG audio packet generation, DME/VPG packet blocks, and 32-symbol DP encoder video/MSA/SDP/audio/CRC/memory-power controls.

These macros are the public register-address API exposed by this header to DCN32 display code. Consumers combine them with sibling mask/shift definitions from `dcn_3_2_0_sh_mask.h` and register-access helpers/macros in the AMD display stack.

## Control Flow

There is no runtime control flow in this chunk. Inclusion-time control flow is limited to the file-level include guard that begins before this range.

At compile time, downstream code includes this header and expands these names into integer register identifiers. Typical control flow around these constants lives in driver modules that configure display links, AUX/I2C transactions, GPIO/HPD pads, DSC engines, HDMI/DP packet encoders, HPO stream encoders, and power sequencing. This chunk only supplies the numeric address and base-index inputs to those register reads, writes, polling loops, and table initializers.

## State And Data Effects

The chunk itself has no state and performs no reads or writes. Its values affect hardware state indirectly when included by DCN32 code:

- A `reg...` macro selects a memory-mapped/display-register offset.
- Its matching `reg..._BASE_IDX` macro selects the register aperture/base table used by access helpers.
- Register writes by consumers can configure audio packet generation, HDMI/TMDS behavior, DP AUX and I2C transactions, GPIO and HPD pads, UNIPHY state, DSC PPS/configuration, backlight and panel sequencing, HPO stream mapping, DP MSA/SDP metadata, CRC, and memory-power controls.
- Register reads by consumers can observe status, CRC results, FIFO/status bits, AUX/I2C status, GPIO pin state, DSC errors, and memory-power states.

Correctness depends on every register macro remaining paired with its exact `_BASE_IDX` macro and on preserving the base-index distinction between ordinary DCN/DIO/DCIO/DSC address space (`2`) and HPO address space (`3`).

## Dependencies

- This header is guarded by `_dcn_3_2_0_OFFSET_HEADER`, declared before the requested range.
- It is included with `dcn/dcn_3_2_0_sh_mask.h` by DCN32 modules such as `dmub_dcn32.c`, `gmc_v11_0.c`, `irq_service_dcn32.c`, `hw_translate_dcn32.c`, `hw_factory_dcn32.c`, `dcn32_resource.c`, and `dcn32_clk_mgr.c`.
- Field-level access depends on sibling mask/shift macros, usually used through local helper macros such as `REG_FIELD`, `REG_SET`, `REG_UPDATE`, `SE_SF`, `DSC_SF`, or related AMD display register abstractions outside this chunk.
- The generated naming convention links repeated instances by suffix: AFMT0-4 map to legacy DIG audio formatter instances, AFMT5 appears under the HPO HDMI stream encoder, AUX0-4 map to five AUX instances, UNIPHY0-4 map to PHY instances, DSCC/DSCCIF/DSC_TOP0-3 map to four DSC instances, and HPO DP stream encoder/APG/VPG/SYM32 instances are numbered 0-3 in this region.
- Bit meanings, reset behavior, timing requirements, and side effects are not described here; they come from hardware documentation and the mask/shift headers.

## Risks And Invariants

- The requested range is not a syntactically or semantically complete subsystem: it starts after `regDIG4_HDMI_ACR_48_0` and ends before the rest of the `VPG9` and `DP_SYM32_ENC3` HPO encoder definitions.
- Macro pairs are the primary invariant. A register offset and its `_BASE_IDX` must stay adjacent and consistent; mismatches could silently target the wrong MMIO aperture.
- The repeated instance families use fixed numeric strides and consistent suffixes. Reordering or deleting one instance can break table-style initialization in consumers that expect `REG_LIST` or `*_REG_LIST` patterns to line up across instances.
- HPO macros in this chunk use base index `3` while most prior DIO/DCIO/DSC macros use base index `2`. Flattening or normalizing all base indexes would be a hardware access bug.
- Some visible blocks contain reserved or spare registers (`UNIPHY_MACRO_CNTL_RESERVED*`, `*_SPARE`). These names do not imply safe general-purpose use; consumers may depend on ASIC-specific behavior.
- DSC blocks expose many PPS and rate-control registers. Bad offsets here would manifest as DSC programming failures, visual corruption, link-training/display-mode failures, or broken error reporting rather than compiler-visible errors.
- AUX/I2C/GPIO/HPD definitions affect hotplug detection and DDC/EDID paths. Incorrect offsets can produce difficult boot/display enumeration failures.
- Because the header is generated, manual edits are high risk unless checked against the generating register database and corresponding `dcn_3_2_0_sh_mask.h` entries.

## Unresolved Cross-Chunk References

- The beginning of the `dcn_dc_dio_dig4_dispdec` block, including the `regDIG4_HDMI_ACR_48_0` address macro paired with line 10198, is before this chunk.
- The rest of the `dcn_dc_hpo_dp_stream_enc3_vpg_vpg_dispdec` block, including `regVPG9_VPG_GENERIC_PACKET_DATA` and following packet/status/memory-power registers, is after this chunk.
- The `dcn_dc_hpo_dp_sym32_enc3_dispdec` block follows this range and is needed for a complete HPO DP stream encoder 3 view.
- Field masks/shifts for all visible registers are outside this offset chunk in `dcn_3_2_0_sh_mask.h`.
- The actual register-access call sites and instance register-list construction live in DCN32 display, GPIO, IRQ, DSC, resource, clock, DMUB, and amdgpu GMC source files outside this range.
- The generator or source register database for this offset header is not visible in the requested lines, so address provenance and hardware-version deltas must be checked elsewhere.
