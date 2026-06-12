# Chunk Research: chunk_0706b90b57c9_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 12197-14655

## Scope

This chunk is a generated AMD DPCS 3.1.4 shift/mask header segment. It contains only C preprocessor constants and register-heading comments; there are no functions, structs, enums, inline helpers, runtime branches, or mutable storage definitions.

The range starts inside `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_ICM_CODE_1`: the register heading and first `RX_DCC_CAL_ICM_CODE__SHIFT` macro are immediately before the requested range, while the reserved shift and masks are inside this chunk. It then covers the tail of RAWAON lane 2, full RAWAON lane 3, full RAWAON lane template `RAWAONLANEX`, support/PLL/analog `SUPX` groups, and the start of `LANEX` digital ASIC/TX groups. The range ends inside `DPCSSYS_CR0_LANEX_DIG_TX_PWRCTL_TX_PSTATE_P0S`, after `TX_P0S_DIG_CLK_EN_MASK`; the remaining masks for that register continue after line 14655.

The visible API surface is 2,133 `#define` directives: 1,068 `__SHIFT` macros and 1,065 `_MASK` macros, grouped under 326 visible register-heading comments. The heading distribution is 16 `RAWAONLANE2`, 82 `RAWAONLANE3`, 82 `RAWAONLANEX`, 112 `SUPX`, and 34 `LANEX` headings.

## APIs And Data Defined

- Each field is exported through generated macro pairs named `DPCSSYS_CR0_<REGISTER>__<FIELD>__SHIFT` and `DPCSSYS_CR0_<REGISTER>__<FIELD>_MASK`.
- These macros describe bit positions and masks for DPCS CR0 PHY/control registers. They are field definitions, not register addresses; the paired address/index definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`.
- Most masks are 16-bit `L` literals, such as `0x0001L`, `0x03FFL`, `0xFC00L`, and `0xFFFFL`.
- RAWAON lane 2 content in this range finishes RX DCC calibration code groups and exposes TX DCC bank address/data/control, MPLL bandgap control, signal-detect output override/input, firmware adaptation/calibration config, lane transceiver-mode override/status, and RX signal-detect filter config.
- RAWAON lane 3 and RAWAONLANEX repeat the same broad schema: AFE/DFE offsets, RX adaptation values for IQ/ATT/VGA/CTLE/DFE taps, adaptation done/status, fast flags, slicer controls, common calibration status, adaptation control registers, MPLL disable, TX/RX override outputs, RX signal-detect calibration/codes, VREFGEN/calibration codes, RX DCC calibration codes, TX DCC bank access, signal-detect controls, firmware config, transceiver mode, and RX signal-detect config.
- SUPX groups define support-block fields for ID code placeholders, refclk/div/HDMI clock overrides, MPLLA/MPLLB override and ASIC input fields, SSC peak/stepsize, charge-pump controls, support and prescaler overrides, level controls, bandgap, analog prescaler/RTUNE/BG controls, MPLL power-control override/status/timers/calibration/DAC output, SSC spread type, clock/reset timing, RTUNE config/status/set values, and analog override/status outputs.
- LANEX groups begin a lane-template interface for digital ASIC control: lane override input, TX override inputs/outputs, RX override inputs/equalization/output, lane/TX/RX ASIC inputs and outputs, RX EQ and CDR/VCO ASIC inputs, OCLA, and TX power-control pstate registers `P0` and the start of `P0S`.

## Control Flow

There is no executable control flow in this chunk. The only ordering convention is generated text order: each comment heading groups the following field macros, and shift definitions generally precede mask definitions for the same register.

The typical consuming flow is:

1. DCN 3.1.4 code includes `dpcs_3_1_4_offset.h` and `dpcs_3_1_4_sh_mask.h`.
2. Register helper or table macros paste register and field names into the generated offset, shift, and mask symbols.
3. MMIO or indirect-register helpers use the offset/index macro to find the register and the shift/mask macro pair to isolate, insert, or poll a field.
4. Hardware state changes occur only in consuming code; this header contributes compile-time constants.

The visible field families are involved in lane bring-up, PLL/clock selection, power sequencing, signal detect, RX adaptation/equalization, DCC calibration, firmware-visible config, and debug override flows when used by callers.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers can affect PHY/lane state including RX adaptation values, DFE tap status, slicer controls, VREF and DCC calibration codes, TX DCC bank access, signal-detect filtering/override state, lane transceiver mode, MPLL enable/disable and power-control state, SSC settings, RTUNE calibration, bandgap/reference controls, analog override outputs, TX/RX request/ack signals, rate/width/pstate fields, and TX pstate power gates.
- Many fields are explicit override gates or override values, commonly named with `OVRD`, `OVRD_EN`, `OVRD_OUT`, or `ASIC_IN`. Incorrect writes through consumers can force hardware-managed PHY state away from normal sequencing.
- `RESERVED_*` and placeholder fields are generated as named masks/shifts. They describe occupied bit ranges but should normally be preserved by read-modify-write users unless the hardware contract says otherwise.

## Dependencies

- Direct source consumer found in this tree: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` includes both `dpcs/dpcs_3_1_4_offset.h` and `dpcs/dpcs_3_1_4_sh_mask.h`.
- Address/index definitions are supplied by `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`; this chunk cannot resolve absolute register locations without that partner header and base-address machinery.
- AMD display register access depends on token-pasting helper macros and read/modify/write helpers outside this chunk. Those helpers must apply the generated masks and shifts consistently.
- Related generated DPCS versions in the same directory, such as `dpcs_3_0_3_sh_mask.h`, `dpcs_4_0_0_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`, expose homologous field layouts but are not substitutes for the DPCS 3.1.4 contract.
- The authoritative legal values, reset defaults, and sequencing rules come from the ASIC register database or hardware documentation, not from this generated header slice.

## Risks And Invariants

- Exact macro spelling is the API. Token-pasting consumers require stable register names, field names, double-underscore `__SHIFT` suffixes, and `_MASK` suffixes.
- Shift and mask pairs must stay coherent. A wrong shift or mask can compile cleanly while corrupting adjacent hardware fields.
- The chunk boundaries break local completeness checks: the first register is missing its heading and first shift macro, and the final `TX_PSTATE_P0S` register is missing several masks after line 14655.
- RAWAONLANE3 and RAWAONLANEX are highly repetitive; a lane-specific macro accidentally copied into the lane-template namespace, or vice versa, would be hard to detect from C syntax alone.
- MPLLA/MPLLB, TX/RX, and override/input/output groups repeat common field shapes. A generator or manual edit that swaps A/B PLL, value/enable, input/output, or lane/template prefixes can target the wrong hardware behavior while preserving valid-looking names.
- Override-enable fields and analog/PLL calibration fields carry high behavioral risk. Misuse by consumers can disturb link training, PLL lock, signal detect, RX adaptation, power sequencing, or debug/test operation.
- Reserved-bit masks are part of the generated map but are not a license for ordinary writes. Callers should preserve reserved bits unless an external hardware specification requires otherwise.
- Some generated spellings may be fixed quirks rather than typos, for example `SHIFT_MASTER_LANE_ORVD_EN` in the LANEX TX override group. Consumers must use the generated spelling unless all generated headers and users are updated together.

## Unresolved Cross-Chunk References

- Lines before 12197 contain the heading and first shift macro for `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_ICM_CODE_1`, plus earlier RAWAON lane 2 calibration groups.
- Lines after 14655 contain the rest of `DPCSSYS_CR0_LANEX_DIG_TX_PWRCTL_TX_PSTATE_P0S`, the subsequent `P1` and later LANEX power/control groups, and the rest of this generated header.
- The matching offset/index macros and any base-address tables are outside this chunk, so field definitions cannot be mapped to absolute MMIO/indirect addresses here.
- The DCN 3.1.4 code paths that decide which fields are actually read, written, or polled are outside this chunk, primarily under AMD display resource/register-access/link/PHY code.
- Legal encodings for multibit fields such as rate, width, pstate, PLL dividers, SSC steps, RTUNE values, VCO/ref load values, adaptation values, DFE taps, CTLE settings, and calibration codes are not defined in this slice.
