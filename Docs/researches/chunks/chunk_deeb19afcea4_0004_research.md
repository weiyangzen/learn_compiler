# Chunk Research: chunk_deeb19afcea4_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`
Line range: 7890-10417

## Scope

This chunk is part of a generated AMD DCN 3.5 register-offset header. It contains preprocessor constants only: each hardware register is exposed as a `#define` for its register offset plus a matching `*_BASE_IDX` macro, almost always set to `2`. There are no C functions, types, conditionals, loops, or direct register accesses in this line range.

The slice contains 2,395 `#define` lines. It starts mid-block at `regDP_AUX4_AUX_SW_DATA` / `0x1fc6` and ends mid-block at `regPWRSEQ0_DC_GPIO_PWRSEQ_CTRL` / `0x2f11`.

## APIs and Register Macro Surface

The API surface is the macro namespace consumed by AMDGPU/DC display code and register-access helper tables. The visible families are:

- Tail of `DP_AUX4`: AUX software data, low-speed data, DPHY TX/RX control/status, GTC sync control/status, and PHY wake control.
- `VPG0` through `VPG4`: generic packet access/data, generic secondary packet frame/immediate update controls, status, memory power, ISRC access/data, and MPEG info registers.
- `AFMT0` through `AFMT4`: audio/video packet formatter registers for ACP, VBI, audio packet controls, audio info, IEC 60958 channel status, CRC, ramp controls, status, infoframe control, interrupt status, audio source control, and memory power.
- `DME0` through `DME4`: `DME_CONTROL` and `DME_MEMORY_CONTROL`.
- `DIG0` through `DIG4`: digital front-end/back-end, output CRC, test patterns, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, TMDS controls, and DIG version registers.
- `DP0` through `DP4`: DisplayPort link, stream, DPHY, training, CRC, secondary data packet, audio M/N, MST/MSE, MSA timing, MSO, DSC, metadata, ALPM, GSP, auxless ALPM, and symbol-count registers.
- DCIO global/chip registers: generic DC registers, clock/ref-clock controls, UNIPHY link/channel crossbar controls, pinstraps, pattern generation, genlock/swaplock pads, soft reset, GPIO/DDC/HPD/GENLK groups, drive-strength and misc chip-level GPIO/control registers.
- `DCIO_UNIPHY0` through `DCIO_UNIPHY4`: reserved UNIPHY macro control ranges. `UNIPHY0` is visible only as an empty address-block marker in this chunk; `UNIPHY1` through `UNIPHY4` define contiguous `UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` ranges.
- Start of `PWRSEQ0`: panel/power-sequencer GPIO enable and control macros.

Address-block comments visible in the chunk:

- `dce_dc_dio_dig0_vpg_vpg_dispdec`, base `0x154a0`
- `dce_dc_dio_dig0_afmt_afmt_dispdec`, base `0x154cc`
- `dce_dc_dio_dig0_dme_dme_dispdec`, base `0x15544`
- `dce_dc_dio_dig0_dispdec`, base `0x0`
- `dce_dc_dio_dp0_dispdec`, base `0x0`
- `dce_dc_dio_dig1_vpg_vpg_dispdec`, base `0x15930`
- `dce_dc_dio_dig1_afmt_afmt_dispdec`, base `0x1595c`
- `dce_dc_dio_dig1_dme_dme_dispdec`, base `0x159d4`
- `dce_dc_dio_dig1_dispdec`, base `0x490`
- `dce_dc_dio_dp1_dispdec`, base `0x490`
- `dce_dc_dio_dig2_vpg_vpg_dispdec`, base `0x15dc0`
- `dce_dc_dio_dig2_afmt_afmt_dispdec`, base `0x15dec`
- `dce_dc_dio_dig2_dme_dme_dispdec`, base `0x15e64`
- `dce_dc_dio_dig2_dispdec`, base `0x920`
- `dce_dc_dio_dp2_dispdec`, base `0x920`
- `dce_dc_dio_dig3_vpg_vpg_dispdec`, base `0x16250`
- `dce_dc_dio_dig3_afmt_afmt_dispdec`, base `0x1627c`
- `dce_dc_dio_dig3_dme_dme_dispdec`, base `0x162f4`
- `dce_dc_dio_dig3_dispdec`, base `0xdb0`
- `dce_dc_dio_dp3_dispdec`, base `0xdb0`
- `dce_dc_dio_dig4_vpg_vpg_dispdec`, base `0x166e0`
- `dce_dc_dio_dig4_afmt_afmt_dispdec`, base `0x1670c`
- `dce_dc_dio_dig4_dme_dme_dispdec`, base `0x16784`
- `dce_dc_dio_dig4_dispdec`, base `0x1240`
- `dce_dc_dio_dp4_dispdec`, base `0x1240`
- `dce_dc_dcio_dcio_dispdec`, base `0x0`
- `dce_dc_dcio_dcio_chip_dispdec`, base `0x0`
- `dce_dc_dcio_dcio_uniphy0_dispdec`, base `0x0`
- `dce_dc_dcio_dcio_uniphy1_dispdec`, base `0x360`
- `dce_dc_dcio_dcio_uniphy2_dispdec`, base `0x6c0`
- `dce_dc_dcio_dcio_uniphy3_dispdec`, base `0xa20`
- `dce_dc_dcio_dcio_uniphy4_dispdec`, base `0xd80`
- `dce_dc_pwrseq0_dispdec_pwrseq_dispdec`, base `0x0`

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order, grouped by generated `// addressBlock` comments.

The repeated DIG/DP/VPG/AFMT/DME layout shows the hardware-instance progression for display links 0-4. Within each instance, the generated offsets are mostly contiguous but include intentional gaps, for example between HDMI/DIG and TMDS ranges, or inside DP DPHY/MSE/ALPM groups. Consumers should treat these as authoritative literal offsets rather than deriving them arithmetically from visible neighboring macros.

## State and Data Model

The chunk models hardware MMIO state as compile-time constants:

- `reg...` macros are register offsets such as `0x2068`, `0x2242`, or `0x2cc1`.
- `reg..._BASE_IDX` macros provide the register base index for the access layer. In this chunk the visible base index value is consistently `2`.
- Address-block comments carry generated metadata: logical IP block name and base address. The offset macros already include the generated address-space placement used by this header, while the comment base addresses document the source block layout.

No mutable software state is introduced. All real state lives in hardware registers that external driver code reads or writes through these offsets.

## Dependencies

This chunk depends on the surrounding generated header conventions:

- Macro naming must match register-list macros, bitfield-mask/shift headers, and AMDGPU/DC access helpers elsewhere in the driver.
- The generated offsets are tied to DCN 3.5 hardware register layout. Changing a value or name can break register programming even if the C compiler still accepts the header.
- The `*_BASE_IDX` value is part of the register access contract. Consumers that combine register offset and base-index arrays require the pair to remain synchronized.

Visible cross-family dependencies include:

- VPG, AFMT, DME, DIG, and DP instance numbers align by link instance. For example, instance 2 uses `VPG2`, `AFMT2`, `DME2`, `DIG2`, and `DP2` blocks with DIG/DP base `0x920`.
- HDMI/TMDS macros are nested under `DIGn`, while DisplayPort link and secondary-data macros are under `DPn`; connector programming code may select one or both families depending on encoder mode.
- DCIO GPIO/DDC/HPD and UNIPHY control macros are shared infrastructure for physical link routing, hotplug, AUX/DDC, and PHY programming that sits below the per-link DIG/DP blocks.

## Risks

- The chunk starts in the middle of the `DP_AUX4` block. The address-block comment and earlier AUX4 macros are outside this range, so a merged report must connect this tail to the preceding chunk.
- The chunk ends immediately after `regPWRSEQ0_DC_GPIO_PWRSEQ_CTRL`, without its matching `_BASE_IDX` line in the requested range. That pair likely continues in the next chunk and should be reconciled there.
- Generated macro families are highly repetitive. Copy/paste or generator mistakes can be subtle: instance suffix, offset, or base-index mismatches may compile but target the wrong hardware register.
- Some address comments have base `0x0` while macros are nonzero, and several blocks share the same base comment, such as DIG/DP pairs for the same instance. Consumers should not infer absolute addressing from comments alone without the register access layer's base-index semantics.
- `DCIO_UNIPHY0` appears as an address-block marker with no register macros in this line range, while `UNIPHY1` through `UNIPHY4` define reserved ranges. This may be intentional because `UNIPHY0` was defined in an earlier chunk, but it is a cross-chunk boundary risk.
- `UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` names expose reserved hardware control offsets. External code should avoid assigning undocumented semantics from the placeholder names.

## Unresolved Cross-Chunk References

- Preceding chunk: complete `DP_AUX4` address block metadata and earlier AUX4 registers before `regDP_AUX4_AUX_SW_DATA`.
- Following chunk: continuation of `PWRSEQ0`, including the expected `regPWRSEQ0_DC_GPIO_PWRSEQ_CTRL_BASE_IDX` and additional power-sequencer registers.
- Earlier/later chunks for other instances: this chunk covers links 0-4 for many DIO families, but any instance 5 or additional AUX/DDC/PWRSEQ families must be checked outside this range.
- Bitfield definitions for these offsets are not in this chunk. Field-level behavior should be resolved against the matching DCN 3.5 mask/shift headers and the driver code that uses these macros.
