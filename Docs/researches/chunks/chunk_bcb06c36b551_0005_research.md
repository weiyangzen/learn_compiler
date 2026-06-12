# Chunk Research: chunk_bcb06c36b551_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`
Line range: 10427-13008

## Scope

This chunk is a generated AMD DCN 3.0.1 register-offset header slice. It contains only preprocessor constants, not executable C. Each visible hardware register is exposed as a `#define` for an offset value, commonly paired with a `<name>_BASE_IDX` define that selects the register base/index group used by AMDGPU/DC display register access macros.

The requested range starts inside the `dce_dc_mpc_mpcc_ogam0_dispdec` address block, after its block header and first OGAM registers. It then covers complete blocks for `MPCC_OGAM1`, `MPCC_OGAM2`, `MPCC_OGAM3`, MPC configuration/output-CSC/RMU/perfmon registers, ABM0-3 backlight registers, VGA indirect spaces, and Azalia/HD-audio indirect spaces through the first part of endpoint7. The chunk ends mid-block in `azf0endpoint7_endpointind`, so the endpoint7 register list continues after this range.

## APIs And Data Defined

- The visible API surface is the macro namespace consumed by AMDGPU display code and generated register-list initializers. There are no structs, functions, inline helpers, or enums in this range.
- `mm...` macros define MMIO-style DC display register offsets. Most have a sibling `mm..._BASE_IDX` define. In this chunk, the display/MPC/ABM register base indexes are primarily `3` for `MPCC_OGAM*`, `MPC_*`, `DC_PERFMON21_*`, and `ABM*_*`.
- `ix...` macros define indirect register indexes for VGA and Azalia register windows. These entries do not have paired `_BASE_IDX` macros in the visible range because they are indirect-address values, not direct MMIO offsets.
- The chunk contains 2,390 `#define` lines.

Major register families visible here:

- Partial `MPCC_OGAM0` output gamma definitions starting at `mmMPCC_OGAM0_MPCC_OGAM_RAMA_REGION_10_11_BASE_IDX`, then the remaining RAMA/RAMB region, gamut remap mode, and gamut remap coefficient offsets.
- Complete `MPCC_OGAM1`, `MPCC_OGAM2`, and `MPCC_OGAM3` blocks. Each block contains OGAM control/LUT registers, RAMA/RAMB start/end/offset/region registers for B/G/R channels, and gamut remap coefficient sets A and B. Their address-block comments show base addresses `0x200`, `0x400`, and `0x600`.
- `dce_dc_mpc_mpc_cfg_dispdec` with MPC clock/debug/reset/configuration and multiplexer-related offsets, including `MPC_CLOCK_CONTROL`, `MPC_SOFT_RESET`, `MPC_CONTROL`, `MPC_DEBUG_CONTROL`, `MPC_TEST_DEBUG_INDEX/DATA`, `MPC_CRC_RESULT_GB/R`, `MPC_GSL_CONTROL`, `MPC_GSL_MUX_CONTROL`, `MPC_OUT_MUX_*`, and `MPC_DWB*_MUX`.
- `dce_dc_mpc_mpc_ocsc_dispdec` with MPC output mux and output CSC coefficient/register groups for outputs 0-3.
- `dce_dc_mpc_mpc_rmu_dispdec` with RMU control, manual flow control, CRC/debug, RMU mux control, RMU OCSC coefficients, 3D LUT control, X/Y/Z region tables, and per-channel 3D LUT start/end/offset definitions for RMU0 and RMU1.
- `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec` with `DC_PERFMON21_*` control/count/high/low offsets.
- `dce_dc_opp_abm0_dispdec` through `dce_dc_opp_abm3_dispdec`, each with ABM/PWM/current-gain/interrupt, backlight target/current, frame average, debug bus, and master-lock registers. Their base addresses step by `0x104`: `0x0`, `0x104`, `0x208`, and `0x30c`.
- VGA indirect index blocks: sequencer (`ixSEQ00`-`ixSEQ04`), CRT controller (`ixCRT00`-`ixCRT22` with gaps), graphics controller (`ixGRA00`-`ixGRA08`), and attribute controller (`ixATTR00`-`ixATTR14`).
- Azalia/HD-audio indirect blocks for F2 codec converter/pin descriptors, audio descriptor registers, sink info, input/output CRC channel result registers, input endpoint F2 codec controls, root F2 codec parameters, stream0-stream15 FIFO/latency/BRA/cumulative request registers, and F0 endpoint0-endpoint7 codec converter/pin controls.

## Control Flow

There is no direct control flow. Runtime behavior comes from code outside this header that includes `dcn_3_0_1_offset.h` and passes these macro constants into generated register access helpers.

Typical consuming flow is:

1. DCN 3.0.1-specific code selects this offset header for the ASIC/display IP version.
2. Register-list macros or hardware blocks combine a symbolic register name with its offset and base index.
3. Common AMDGPU/DC read-modify-write helpers issue MMIO or indirect-register accesses to the selected register.
4. Higher-level display paths program MPC composition, output gamma, gamut remap, ABM backlight control, VGA compatibility, or Azalia audio state through those helper-generated register lists.

The `ix...` indirect definitions are expected to be used with an address/data or indexed-register path rather than with direct `mm...` MMIO access. The chunk itself does not show the accessor selection.

## State And Data Effects

- The header defines compile-time constants only. It does not allocate storage, mutate state, or perform I/O.
- When consumed, the `mm...` constants determine which hardware registers are read or written for display pipeline state. Wrong values would redirect writes to unrelated registers or leave intended hardware state unchanged.
- The `MPCC_OGAM*` and MPC OCSC/RMU constants influence color pipeline state indirectly: output gamma LUT programming, gamut remap matrices, output CSC matrices, RMU LUTs, and composition muxing.
- The `ABM*` constants influence adaptive backlight/PWM state indirectly, including current gain, target/current backlight level, frame average, and interrupt/debug state.
- The Azalia constants influence display-audio state indirectly: codec parameters, converter format/stream selection, audio descriptors, sink information, CRC result reads, stream FIFO and latency controls, endpoint pin controls, audio enable status, and audio interrupt/status registers.
- The VGA constants expose legacy indexed VGA register addresses and are stateful only when external code writes through the VGA index/data mechanism.

## Dependencies

- This file is included by DCN 3.0.1-specific display code; one visible repository include is `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c`.
- Consumers depend on sibling generated headers for bit masks and shifts, such as DCN 3.0.1 `*_sh_mask.h` files. This chunk provides offsets only; field layout is outside this range.
- The constants depend on the broader AMDGPU/DC register access framework that interprets `mm...` and `_BASE_IDX` values, including SOC15/DCN register base tables and generated `REG_LIST`-style macros.
- The indirect `ix...` constants depend on separate indexed-register access mechanisms for VGA and Azalia address spaces.
- Correct use also depends on surrounding portions of this same header for adjacent blocks. The chunk starts and ends inside address-block sequences rather than at complete file-level boundaries.

## Risks And Invariants

- This is generated hardware interface data. Manual edits are high risk because names, offsets, and base indexes must match the ASIC register database.
- The chunk boundary starts in the middle of `MPCC_OGAM0`; the address-block comment and earlier OGAM0 control/LUT/start-register definitions are before line 10427. Any per-block analysis must merge this range with the preceding chunk for a complete OGAM0 view.
- The chunk boundary ends in the middle of `azf0endpoint7_endpointind`; only endpoint7 definitions through `ixAZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR8` are visible here. Later endpoint7 pin controls, sink info, hot-plug, override, and status definitions continue after line 13008.
- The `mm..._BASE_IDX` companion macros are part of the ABI between generated offset headers and register access macros. A correct numeric offset with a wrong base index can still address the wrong register block.
- Repeated block patterns rely on consistent per-instance spacing: `MPCC_OGAM1/2/3` are structurally identical with base-address comments stepping by `0x200`, and `ABM0/1/2/3` step by `0x104`. Any missing or shifted definition would break generated per-instance register lists.
- Many Azalia endpoint and stream blocks repeat nearly identical index values with only the endpoint/stream number changed. Copy/paste or generation errors would be hard to catch by type checking because every entry is a preprocessor constant.
- Since these are macros, there is no namespace safety beyond naming convention. Conflicting includes or accidental redefinitions would be preprocessor-level failures or silent value substitution depending on include order.

## Unresolved Cross-Chunk References

- The beginning of `dce_dc_mpc_mpcc_ogam0_dispdec`, including its block header, base address, OGAM control/LUT definitions, and first RAMA region definitions, is before line 10427.
- The completion of `azf0endpoint7_endpointind` is after line 13008, and subsequent Azalia input endpoint blocks may also continue later in the file.
- The file prologue, include guards, generated-source provenance, and ASIC-family context are outside this chunk.
- Bit-field masks/shifts for these register offsets are not in this offset header slice and must be read from the corresponding generated mask header(s).
- Actual call sites that program MPCC OGAM, MPC OCSC/RMU, ABM, VGA, or Azalia registers are outside this chunk; this range only names the address/index constants they would use.
- Hardware sequencing requirements, locking, polling, interrupt handling, and validation for these registers are not visible here and must be inferred from display/audio driver consumers.
