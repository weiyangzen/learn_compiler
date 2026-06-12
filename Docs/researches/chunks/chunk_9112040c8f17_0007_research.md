# Chunk Research: chunk_9112040c8f17_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`
Line range: 15508-18022

## Scope

This chunk is the final slice of the DCN 3.0.0 register offset header. It contains only preprocessor definitions and address block comments; there are no C declarations, functions, structs, enums, or executable statements in the requested range.

The range starts mid-block in the `MPC_RMU0` register-offset family, continues through `MPC_RMU1` and `MPC_RMU2` shaper/3DLUT offsets, then covers DC perfmon, HPO top, ABM, HDA/Azalia, VGA indirect, stream, endpoint, and input endpoint indirect register names. It ends with the file-level `#endif`.

## APIs And Data Defined

- The chunk defines 2,280 preprocessor constants consumed as hardware register offsets or indirect indices.
- `mm*` macros name memory-mapped register offsets, usually paired with `<name>_BASE_IDX` macros. In this range, most display-controller `mm*` base-index values are `3`; HDA/Azalia controller registers use base index `1`; Azalia endpoint immediate command interface registers use base index `0`.
- `ix*` macros name indexed/indirect register offsets for VGA sequencer/CRT/graphics/attribute spaces and Azalia codec, descriptor, sink-info, CRC, stream, endpoint, and input endpoint spaces.
- The first 343 visible definitions are a continuation of an earlier MPC RMU address block. The visible part finishes `MPC_RMU0` shaper RAM A/B regions and 3DLUT registers, then defines the same shaper, RAM region, and 3DLUT families for `MPC_RMU1` and `MPC_RMU2`.
- The first complete address block in this chunk is `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`, defining `DC_PERFMON28`, `DME4`, `DME5`, and `DME6` counters/control/memory-control offsets at base address comment `0x264f0`.
- `dce_dc_hpo_hpo_top_dispdec` defines HPO top clock, reset, PHY/link MUX, debug, and `DC_PERFMON29` offsets at base address comment `0x1a698`.
- `dce_dc_opp_abm0_dispdec` through `dce_dc_opp_abm5_dispdec` define six repeated ABM instances. Each block has 120 macros covering backlight PWM levels/duty cycle/update rate/register locks, ABM control and IPCSC coefficient selection, ACE slopes/thresholds/misc controls, luma statistic counters, histogram sample and result registers, and `BL_MASTER_LOCK`.
- `dce_dc_hda_azcontroller_azdec` defines HDA/Azalia controller registers such as CORB/RIRB pointers and controls, wall-clock counter aliases, wake control/status, global capabilities/control/status, stream sync, interrupt control/status, and debug controls.
- Azalia endpoint/input endpoint top-level blocks define immediate command interface data/index registers for output and input endpoints.
- VGA indirect blocks define classic `ixSEQ00`-`ixSEQ04`, `ixCRT00`-`ixCRT22`, `ixGRA00`-`ixGRA08`, and `ixATTR00`-`ixATTR14` index values.
- Azalia codec-related indirect blocks define F2 codec converter, pin, audio descriptor, sink information, CRC result, root/function parameter, stream latency, output endpoint, and input endpoint register indices.
- `azf0stream0_streamind` through `azf0stream15_streamind` are 16 repeated stream blocks, each defining FIFO size, latency counter control, worst-case latency, cumulative latency, and cumulative request count indices.
- `azf0endpoint0_endpointind` through `azf0endpoint7_endpointind` are 8 repeated output endpoint blocks, each defining 71 codec converter/pin/audio descriptor/sink/audio-status indices from `0x0001` through `0x006e` with gaps matching the hardware index map.
- `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind` are 8 repeated input endpoint blocks, each defining 23 input converter and input pin/control indices from `0x0001` through `0x0068`.

## Control Flow

There is no runtime control flow in this chunk. The file is a generated-style offset map included by AMDGPU/DC display code and compiled through macro expansion.

Runtime behavior occurs in consumers outside this file when register access helpers combine a macro such as `mmABM0_DC_ABM1_CNTL` or `ixAZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_CONTROL_HOT_PLUG_CONTROL` with the correct access path. `mm*` offsets are used for direct MMIO register reads/writes, while `ix*` offsets are used with the relevant indirect-index/data mechanisms for VGA or Azalia codec spaces.

## State And Data Effects

- This header directly mutates no state and allocates no storage.
- Its constants are compile-time state shared across the display driver. If an offset is used by a register access macro, the value determines which hardware register or indirect index is read or written.
- Hardware-visible state affected by consumers includes MPC RMU shaper and 3DLUT programming, display performance counters, HPO control/debug registers, ABM/backlight behavior, HDA/Azalia audio controller and codec state, VGA indexed registers, stream latency counters, endpoint pin controls, sink information, CRC results, and input endpoint status/infoframe registers.
- The repeated ABM, endpoint, input endpoint, and stream blocks rely on instance-numbered macro names rather than arrays or tables in this header.

## Dependencies

- The chunk depends on the file-level include guard and earlier header context outside the requested range. The closing `#endif` at line 18022 terminates that guard or conditional.
- Consumers must include the matching register mask/shift header, typically a sibling generated header, to interpret fields within these offsets.
- `mm*` macros depend on AMD display register access infrastructure that understands base-index values and address spaces. The base-index suffixes are not meaningful by themselves without those accessors.
- `ix*` macros depend on indirect access pathways for VGA and HDA/Azalia endpoint spaces; their numeric values are local indices, not normal MMIO offsets.
- The visible address block comments encode hardware block grouping and base address hints, but they are comments only. Any tooling that reconstructs register maps must parse them separately from the `#define` constants.

## Risks And Invariants

- The chunk starts in the middle of the `MPC_RMU0` family. A standalone parser must not assume line 15508 begins a complete address block or complete macro family.
- The final `#endif` is visible here, but its opening directive is outside this chunk. Removing or duplicating it would break the whole header, not just this range.
- Macro names are part of the driver ABI at source level. Renaming a define can break consumers even if the numeric value remains correct.
- Numeric offsets must remain aligned with the exact DCN 3.0.0 hardware register map. A one-line insertion, deletion, or copy/paste drift in repeated generated blocks could route reads or writes to the wrong hardware register.
- Base-index values are as important as offsets for direct `mm*` registers. Using an offset with the wrong base index can address the wrong register aperture.
- Repeated blocks intentionally reuse the same indirect numeric indices for different endpoint or stream instances. They differ by macro prefix and by the selected indirect target, not by the literal index value.
- Some register-number sequences have gaps, such as Azalia codec endpoint indices. Those gaps appear intentional and should not be compacted by automated normalization.
- Because this is a generated hardware header, manual edits are high risk unless validated against the generator or authoritative register database.

## Unresolved Cross-Chunk References

- The beginning of the file, include guard, licensing/header context, and earlier address blocks are outside this chunk.
- The `MPC_RMU0` address block begins before line 15508, so the exact addressBlock comment and base address for the first visible continuation are unresolved here.
- Field masks, bit shifts, reset values, and semantic descriptions for these registers are not in this offset header slice.
- All code that reads or writes these macros is outside the requested range. Cross-checking actual access patterns requires searching AMDGPU/DC display, audio, ABM, MPC, HPO, and Azalia code.
- The source or generator that produced the repeated ABM, endpoint, stream, and input endpoint blocks is not visible in this chunk.
