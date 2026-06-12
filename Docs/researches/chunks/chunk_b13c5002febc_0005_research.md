# Chunk Research: chunk_b13c5002febc_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`
Line range: 10220-12716

## Scope

This chunk is a generated-style AMD DCE 12.0 register offset header segment. It contains only preprocessor constants: `mm...` register offset macros and matching `mm..._BASE_IDX` macros. There are no C declarations, functions, structs, enums, conditionals, or executable statements in the requested range.

The range starts in the middle of the `DP0` DisplayPort register block and ends in the middle of the `DCIO_UNIPHY1` reserved macro-control block. All visible `_BASE_IDX` values are `2`, meaning consumers combine these offsets with SOC15 segment base index 2 through register helper macros.

The visible segment contains 2,429 `#define` lines: 1,215 register offset macros and 1,214 `_BASE_IDX` macros. The one-count mismatch is because line 12716 includes `mmDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED90`, while its `_BASE_IDX` pair is just outside the chunk at line 12717.

## APIs And Data Defined

The chunk exports compile-time register-address constants for DCE 12.0 display hardware. These constants are the API surface: code includes this header and uses token-pasting helpers such as `SR`, `SRI`, `REG_SET`, `REG_UPDATE`, and `REG_GET` to convert logical register names into MMIO offsets.

Visible address blocks:

- Lines 10220-10307: tail of `mmDP0_*`, covering DP0 video MSA/VBID, video interrupt control, DPHY training/symbol/scrambler/CRC/fast-training controls, secondary-data packet/audio timing registers, MSE/SAT controls, HBR2 pattern control, and MSE SAT status registers. The block began before this chunk.
- Lines 10310-10475: `dce_dc_dig1_dispdec`, base address comment `0x400`, defining `mmDIG1_*` stream encoder offsets from `DIG_FE_CNTL` through `AFMT_CNTL`.
- Lines 10478-10591: `dce_dc_dp1_dispdec`, base address comment `0x400`, defining the full visible DP1 link block from `DP_LINK_CNTL` through `DP_MSE_SAT2_STATUS`.
- Lines 10594-10759: `dce_dc_dig2_dispdec`, base `0x800`, defining the same DIG register pattern for DIG2.
- Lines 10762-10875: `dce_dc_dp2_dispdec`, base `0x800`, defining the same DP register pattern for DP2.
- Lines 10878-11043: `dce_dc_dig3_dispdec`, base `0xc00`, defining the same DIG register pattern for DIG3.
- Lines 11046-11159: `dce_dc_dp3_dispdec`, base `0xc00`, defining the same DP register pattern for DP3.
- Lines 11162-11327: `dce_dc_dig4_dispdec`, base `0x1000`, defining the same DIG register pattern for DIG4.
- Lines 11330-11443: `dce_dc_dp4_dispdec`, base `0x1000`, defining the same DP register pattern for DP4.
- Lines 11446-11611: `dce_dc_dig5_dispdec`, base `0x1400`, defining the same DIG register pattern for DIG5.
- Lines 11614-11727: `dce_dc_dp5_dispdec`, base `0x1400`, defining the same DP register pattern for DP5.
- Lines 11730-11895: `dce_dc_dig6_dispdec`, base `0x1800`, defining the same DIG register pattern for DIG6.
- Lines 11898-12011: `dce_dc_dp6_dispdec`, base `0x1800`, defining the same DP register pattern for DP6.
- Lines 12014-12335: `dce_dc_dcio_uniphy0_dispdec`, base `0x0`, defining `mmDCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED159`.
- Lines 12338-12371: `dce_dc_dc_combophycmregs0_dispdec`, base `0x0`, defining common COMBOPHY register offsets: fuses, lane power management, TX control, TMDP, lane resets, Z calibration, and RFU registers.
- Lines 12374-12503: `dce_dc_dc_combophytxregs0_dispdec`, base `0x0`, defining four repeated lane groups for COMBOPHY TX registers. Each lane has command-bus TX control, margin/de-emphasis, global command-bus control, and `TX_DISP_RFU0` through `TX_DISP_RFU12`.
- Lines 12506-12531: `dce_dc_dc_combophypllregs0_dispdec`, base `0x0`, defining COMBOPHY PLL frequency, bandwidth, calibration, loop, regulator, observe, and DFT output offsets.
- Lines 12534-12716: start of `dce_dc_dcio_uniphy1_dispdec`, base `0x320`, defining `mmDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED90`; the block continues after the chunk.

The DIG blocks define 82 register offsets per instance. The repeated stream encoder families include front-end and back-end controls, output CRC, pattern generation, FIFO status, HDMI packet/control/status registers, AFMT audio/infoframe/generic packet registers, HDMI ACR values and status, TMDS controls, version/lane-enable, and final AFMT control.

The full visible DP1-DP6 blocks define 56 register offsets per instance. Their families cover link control, pixel format, MSA colorimetry/timing, stream control, steer FIFO, video N/M, link framing, HBR2 eye pattern, VBID, video interrupts, DPHY training/symbol/8b10b/PRBS/scrambler/CRC/fast-training controls, secondary packet/audio timing registers, MSE rate/SAT/link timing/misc controls, HBR2 pattern control, and MSE SAT status.

## Control Flow

There is no direct control flow in this range. The runtime path is indirect:

- DCE 12.0 display modules include `dce_12_0_offset.h` together with `dce_12_0_sh_mask.h`, `soc15_hw_ip.h`, and ASIC base-offset headers.
- Register table macros expand these constants at compile time. For example, DCE resource and hardware modules use helpers equivalent to `BASE(mmREG_BASE_IDX) + mmREG` to populate register-offset structures.
- Later encoder/link/PHY code uses those structures through `REG_SET`, `REG_UPDATE`, `REG_GET`, `generic_reg_set_soc15`, `generic_reg_update_soc15`, and `dm_read_reg_soc15` style helpers.
- Hardware behavior is controlled by consumers outside this chunk: stream encoder setup uses DIG/HDMI/AFMT/TMDS offsets; link encoder and DisplayPort paths use DP offsets; PHY/link bring-up and diagnostics may use UNIPHY/COMBOPHY offsets.

Because this file contributes constants only, branch decisions, sequencing, polling, interrupt handling, lane training, audio packet setup, and error recovery all live in other driver files.

## State And Data Effects

The macros themselves hold no mutable C state. They affect state only when consumers expand them into MMIO addresses and perform register reads or writes.

State reachable through these offsets includes:

- Display stream encoder state for DIG1-DIG6: source selection, front-end/back-end enable, output CRC state, test-pattern state, FIFO status, HDMI mode and packet generation, AFMT/audio/infoframe packet contents, TMDS control symbols, and lane enable/version registers.
- DisplayPort link state for DP0 tail and DP1-DP6: stream control, link framing, MSA timing values, DPHY training and test-pattern controls, scrambler/8b10b/CRC state, secondary-data packet and audio timestamping state, multi-stream transport MSE/SAT state, and status registers.
- PHY state for UNIPHY0/UNIPHY1 and COMBOPHY0: reserved macro-control windows, common PHY fuses/configuration, lane reset/power/TX/de-emphasis controls, PLL frequency/bandwidth/calibration/loop/regulator controls, observe registers, and DFT output.

All visible offsets are raw numeric constants. There is no locking, ordering, endianness handling, or validation in this header; those concerns belong to the MMIO helper layer and the hardware programming sequences that consume the macros.

## Dependencies

- This chunk depends on the surrounding header contract that every register offset macro used by SOC15 helpers has a matching `_BASE_IDX` macro. That contract is visible throughout this range, except for the final cross-chunk pair at line 12716/12717.
- Consumers depend on `soc15_hw_ip.h` and ASIC base-offset headers such as `vega10_ip_offset.h` to define `BASE(...)`/segment values used with `_BASE_IDX`.
- Consumers also depend on `dce_12_0_sh_mask.h` for field masks and shifts. This offset header names register addresses only; it does not define bitfields.
- Display Core modules that include this header include DCE 12.0 timing generator, IRQ service, HW sequencer, GPIO translation/factory, and resource code. Resource code uses macros like `SR(reg_name)` and `SRI(reg_name, block, id)` to initialize register tables from `mm...` symbols.
- Logical users for these specific macro families include `dce_stream_encoder.h` for DIG/HDMI/AFMT/TMDS registers and `dce_link_encoder.h` for DP link registers.

## Risks And Invariants

- Pair integrity is critical. Most consuming macros assume both `mmFOO` and `mmFOO_BASE_IDX` exist. A missing or renamed `_BASE_IDX` macro creates build failures; an incorrect value can target the wrong SOC15 segment at runtime.
- The chunk boundary creates a visible incomplete pair: `mmDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED90` is present at line 12716, but `mmDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED90_BASE_IDX` is outside the requested range at line 12717.
- Repetition across DIG1-DIG6 and DP1-DP6 is an invariant. Instance offsets progress by display block base comments (`0x400`, `0x800`, `0xc00`, `0x1000`, `0x1400`, `0x1800`) and by matching macro names. A single copied value from the wrong instance would direct one encoder/link operation to the wrong hardware block.
- The chunk starts in the middle of DP0. Earlier DP0 offsets such as link control and pixel/MSA setup are outside this chunk, while later DP0 DPHY/secondary/MSE offsets are inside. Any per-instance completeness check must include the previous chunk.
- The UNIPHY and COMBOPHY reserved/RFU names do not document bit-level semantics. Writing to these registers without the matching programming guide or existing validated sequence is risky because reserved fields can have silicon-specific effects.
- These constants are likely generated from hardware register databases. Manual edits are high risk unless regenerated and compared against the authoritative ASIC register spec.
- Address aliases are possible by design in different address blocks, such as UNIPHY0 and COMBOPHY common offsets beginning around `0x213e`. Correct interpretation depends on block/base selection, not just the raw offset number.

## Unresolved Cross-Chunk References

- The `dce_dc_dp0_dispdec` block starts before line 10220. Its block comment, base address, and earlier DP0 macros are outside this chunk.
- The `dce_dc_dcio_uniphy1_dispdec` block continues after line 12716, starting with the missing `_BASE_IDX` for `RESERVED90` and subsequent `RESERVED91+` macros.
- Field masks and shifts for all visible registers are in `dce_12_0_sh_mask.h`, outside this chunk.
- The actual register-table initializers and runtime programming sequences that consume these offsets are in DCE display modules outside this chunk.
- Hardware meaning for reserved/RFU UNIPHY and COMBOPHY registers is not inferable from this offset header alone.
