# Chunk Research: chunk_691d36550ce6_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`
Line range: 7879-10406

## Scope

This chunk is a generated AMD DCN 3.5.1 register-offset header segment. It contains preprocessor constants only: each visible hardware register normally has one `reg...` offset macro and one matching `reg..._BASE_IDX` macro. There are no C functions, structs, enums, conditionals, loops, includes, or direct MMIO operations in this range.

The slice contains 2,395 `#define` lines: 1,198 register-offset macros and 1,197 `*_BASE_IDX` macros. The mismatch is because the requested line range ends on `regPWRSEQ0_PANEL_PWRSEQ_DELAY1` before its matching `_BASE_IDX` line. All visible `*_BASE_IDX` values in this chunk are `2`.

The range starts mid-address-block at the tail of `DP_AUX4` and ends mid-address-block at the start of `PWRSEQ0`.

## APIs and Register Macro Surface

The public API surface is the macro namespace consumed by AMDGPU/DC display code and generated register tables. The visible macro families are:

- Tail of `DP_AUX4`: DPHY RX control/status, DPHY TX status, GTC sync control/error/status, GTC sync controller status, and AUX PHY wake control.
- `VPG0` through `VPG4`: generic packet access/data, generic secondary packet frame/immediate update controls, generic status, memory power, ISRC access/data, and MPEG info registers.
- `AFMT0` through `AFMT4`: ACP, VBI packet control, audio packet controls, audio info, IEC 60958 channel-status registers, audio CRC control/result, ramp controls, status, infoframe control, interrupt status, audio source control, and memory power.
- `DME0` through `DME4`: `DME_CONTROL` and `DME_MEMORY_CONTROL`.
- `DIG0` through `DIG4`: digital front-end/back-end controls, clock/enables, output CRC, clock/test/random patterns, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, TMDS controls, and `DIG_VERSION`.
- `DP0` through `DP4`: DisplayPort link, stream, DPHY, training, CRC, secondary packet, audio M/N, MST/MSE, MSA timing, MSO, DSC, metadata, ALPM, GSP, auxless ALPM, and symbol-count registers.
- DCIO global/chip registers: generic DC registers, clock/ref-clock controls, UNIPHY link/channel crossbar controls, pinstraps, pattern generation, genlock/swaplock pads, soft reset, GPIO/DDC/HPD/GENLK groups, drive-strength controls, and AUX/I2C pad power status.
- `DCIO_UNIPHY0` through `DCIO_UNIPHY4`: `UNIPHY0` appears as an empty address-block marker in this range; `UNIPHY1` through `UNIPHY4` define contiguous `UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` ranges.
- Start of `PWRSEQ0`: panel/power-sequencer GPIO enable/control/mask/output, panel power-sequence control/state, and the first delay register.

Address-block comments visible in this chunk:

- Continuation of `dce_dc_dio_dp_aux4_dispdec`, base `0x1c0` from the preceding lines, 8 visible register macros from `regDP_AUX4_AUX_DPHY_RX_CONTROL1` at line 7879 through `regDP_AUX4_AUX_PHY_WAKE_CNTL` at line 7893.
- `dce_dc_dio_dig0_vpg_vpg_dispdec`, base `0x154a0`, 10 register macros from `regVPG0_VPG_GENERIC_PACKET_ACCESS_CTRL` through `regVPG0_VPG_MPEG_INFO1`.
- `dce_dc_dio_dig0_afmt_afmt_dispdec`, base `0x154cc`, 20 register macros from `regAFMT0_AFMT_ACP` through `regAFMT0_AFMT_MEM_PWR`.
- `dce_dc_dio_dig0_dme_dme_dispdec`, base `0x15544`, 2 register macros.
- `dce_dc_dio_dig0_dispdec`, base `0x0`, 55 register macros from `regDIG0_DIG_FE_CNTL` through `regDIG0_DIG_VERSION`.
- `dce_dc_dio_dp0_dispdec`, base `0x0`, 88 register macros from `regDP0_DP_LINK_CNTL` through `regDP0_DP_LINK_SYMBOL_COUNT_CONTROL`.
- `dce_dc_dio_dig1_vpg_vpg_dispdec`, base `0x15930`, 10 register macros.
- `dce_dc_dio_dig1_afmt_afmt_dispdec`, base `0x1595c`, 20 register macros.
- `dce_dc_dio_dig1_dme_dme_dispdec`, base `0x159d4`, 2 register macros.
- `dce_dc_dio_dig1_dispdec`, base `0x490`, 55 register macros.
- `dce_dc_dio_dp1_dispdec`, base `0x490`, 88 register macros.
- `dce_dc_dio_dig2_vpg_vpg_dispdec`, base `0x15dc0`, 10 register macros.
- `dce_dc_dio_dig2_afmt_afmt_dispdec`, base `0x15dec`, 20 register macros.
- `dce_dc_dio_dig2_dme_dme_dispdec`, base `0x15e64`, 2 register macros.
- `dce_dc_dio_dig2_dispdec`, base `0x920`, 55 register macros.
- `dce_dc_dio_dp2_dispdec`, base `0x920`, 88 register macros.
- `dce_dc_dio_dig3_vpg_vpg_dispdec`, base `0x16250`, 10 register macros.
- `dce_dc_dio_dig3_afmt_afmt_dispdec`, base `0x1627c`, 20 register macros.
- `dce_dc_dio_dig3_dme_dme_dispdec`, base `0x162f4`, 2 register macros.
- `dce_dc_dio_dig3_dispdec`, base `0xdb0`, 55 register macros.
- `dce_dc_dio_dp3_dispdec`, base `0xdb0`, 88 register macros.
- `dce_dc_dio_dig4_vpg_vpg_dispdec`, base `0x166e0`, 10 register macros.
- `dce_dc_dio_dig4_afmt_afmt_dispdec`, base `0x1670c`, 20 register macros.
- `dce_dc_dio_dig4_dme_dme_dispdec`, base `0x16784`, 2 register macros.
- `dce_dc_dio_dig4_dispdec`, base `0x1240`, 55 register macros.
- `dce_dc_dio_dp4_dispdec`, base `0x1240`, 88 register macros.
- `dce_dc_dcio_dcio_dispdec`, base `0x0`, 22 register macros from `regDC_GENERICA` through `regDCIO_SOFT_RESET`.
- `dce_dc_dcio_dcio_chip_dispdec`, base `0x0`, 54 register macros from `regDC_GPIO_GENERIC_MASK` through `regAUXI2C_PAD_ALL_PWR_OK`.
- `dce_dc_dcio_dcio_uniphy0_dispdec`, base `0x0`, no register macros visible in this range.
- `dce_dc_dcio_dcio_uniphy1_dispdec`, base `0x360`, 58 reserved register macros.
- `dce_dc_dcio_dcio_uniphy2_dispdec`, base `0x6c0`, 58 reserved register macros.
- `dce_dc_dcio_dcio_uniphy3_dispdec`, base `0xa20`, 58 reserved register macros.
- `dce_dc_dcio_dcio_uniphy4_dispdec`, base `0xd80`, 58 reserved register macros.
- `dce_dc_pwrseq0_dispdec_pwrseq_dispdec`, base `0x0`, 7 visible register macros from `regPWRSEQ0_DC_GPIO_PWRSEQ_EN` through `regPWRSEQ0_PANEL_PWRSEQ_DELAY1`.

## Control Flow

There is no runtime control flow. The only sequencing is declaration order in the generated header, grouped by `// addressBlock` and `// base address` comments.

The major pattern is a repeated display-link instance layout. For instances 0-4, the generated order is VPG, AFMT, DME, DIG, and DP. DIG and DP for each instance share the same comment base address progression: instance 0 uses `0x0`, instance 1 uses `0x490`, instance 2 uses `0x920`, instance 3 uses `0xdb0`, and instance 4 uses `0x1240`. VPG/AFMT/DME blocks use their own higher generated base comments.

The macro offset order is mostly contiguous within subgroups but has intentional gaps. For example, DIG blocks jump from HDMI/BE controls into TMDS ranges, DP blocks contain gaps around DPHY, MSE, secondary-packet, ALPM, and GSP-related ranges, and DCIO/UNIPHY ranges are grouped separately. Consumers should use the literal macro values rather than deriving offsets from neighboring names.

## State and Data Model

This chunk models hardware MMIO register state as compile-time constants:

- `reg...` macros define numeric register offsets, such as `0x2068` for `regVPG0_VPG_GENERIC_PACKET_ACCESS_CTRL`, `0x2242` for the first visible `VPG1` macro, and `0x2cc1` for `regDCIO_UNIPHY4_UNIPHY_MACRO_CNTL_RESERVED57`.
- `reg..._BASE_IDX` macros define the register base index used by the AMDGPU/DC register access layer. In this chunk every visible base index is `2`.
- Address-block comments provide generated metadata about logical hardware blocks and base addresses, but the executable C-facing interface is the set of macros.

No mutable software state is introduced here. Real state lives in hardware registers that external driver code reads or writes through these generated offsets and matching mask/shift definitions.

## Dependencies

This chunk depends on generated-header conventions shared across AMD DCN register files:

- Macro names must stay synchronized with register-list tables, mask/shift headers, and driver code that uses the `reg...` identifiers.
- Each offset macro and its `*_BASE_IDX` partner form a contract for the register access layer. Missing, renamed, or mismatched pairs can compile in some contexts but break table initializers or target the wrong base.
- The values are DCN 3.5.1-specific hardware addresses. They should not be generalized to other DCN versions without comparing the corresponding generated offset headers.

Visible cross-family dependencies include:

- VPG, AFMT, DME, DIG, and DP instance numbers align by display link. Code selecting link instance 3, for example, would expect `VPG3`, `AFMT3`, `DME3`, `DIG3`, and `DP3` macro families to describe related hardware paths.
- HDMI/TMDS controls are exposed under `DIGn`, while DisplayPort link, DPHY, secondary packet, MST/MSE, DSC, and ALPM controls are exposed under `DPn`. Encoder programming code may use one or both families depending on output mode.
- DCIO GPIO/DDC/HPD/GENLK and UNIPHY macros are shared lower-level infrastructure for physical routing, hotplug, AUX/DDC behavior, and PHY/link control below the per-link DIG/DP blocks.
- PWRSEQ macros feed panel power and backlight sequencing paths, but this chunk includes only the beginning of `PWRSEQ0`.

## Risks

- The chunk starts in the middle of `dce_dc_dio_dp_aux4_dispdec`; the address-block comment and earlier `DP_AUX4` macros are outside this line range.
- The chunk ends on `regPWRSEQ0_PANEL_PWRSEQ_DELAY1` without the following `regPWRSEQ0_PANEL_PWRSEQ_DELAY1_BASE_IDX`, so this range has one unpaired offset macro by construction.
- The register families are highly repetitive. Instance suffix errors, copied offsets, or incorrect base-index values would be hard to catch visually and could still compile while programming the wrong hardware register.
- Several blocks use comment base address `0x0` while the register offsets are nonzero, and DIG/DP pairs share per-instance base comments. The comments should not be treated as a complete addressing formula without the register access layer's base-index semantics.
- `dce_dc_dcio_dcio_uniphy0_dispdec` appears as an address-block marker with no visible macros, while `UNIPHY1` through `UNIPHY4` contain full reserved ranges. This may be a cross-chunk boundary artifact.
- The `UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` macros expose reserved hardware offsets. Their names do not document field semantics and should not be interpreted beyond register address availability.

## Unresolved Cross-Chunk References

- Preceding chunk: complete `DP_AUX4` block metadata and earlier AUX4 registers before `regDP_AUX4_AUX_DPHY_RX_CONTROL1`.
- Following chunk: completion of `PWRSEQ0`, starting with the expected `_BASE_IDX` for `regPWRSEQ0_PANEL_PWRSEQ_DELAY1` and additional power-sequencer/backlight registers.
- Other chunks: any link instance beyond 0-4, additional AUX/DDC definitions, and additional PWRSEQ instances are outside this range.
- Field-level behavior is unresolved here. The matching DCN 3.5.1 mask/shift headers and driver call sites are needed to determine bit meanings, legal values, side effects, and sequencing requirements for each register.
