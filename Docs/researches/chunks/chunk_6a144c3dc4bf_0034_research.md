# Chunk Research: chunk_6a144c3dc4bf_0034

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 78711-81104

## Scope

This chunk is a middle slice of the generated DPCS 4.2.2 shift/mask header. It contains C preprocessor bitfield definitions for CR3 DPCS registers, spanning the tail of `DPCSSYS_CR3_RAWAONLANE3`, the corresponding `DPCSSYS_CR3_RAWAONLANEX` generic-lane block, a large `DPCSSYS_CR3_SUPX` supervisor/PLL/analog block, and the beginning of `DPCSSYS_CR3_LANEX` ASIC lane interface definitions.

The content is data-only. It defines 2,125 `#define` entries in this requested range: 1,070 `__SHIFT` constants and 1,055 `_MASK` constants, grouped by 272 visible register comment headers. There are no functions, structs, typedefs, enums, includes, conditionals, loops, or executable statements in this range.

The range starts inside the `DPCSSYS_CR3_RAWAONLANE3_DIG_RX_DCC_CAL_ICM_CODE_0` register block: the comment and first `RX_DCC_CAL_ICM_CODE__SHIFT` macro are immediately before line 78711. The range ends inside `DPCSSYS_CR3_LANEX_DIG_ASIC_RX_OVRD_IN_6`: this chunk contains only its shift macros, while its masks continue after line 81104.

## APIs And Data Defined

The API surface is a generated macro contract for register bitfields. Consumers include this header with the matching DPCS 4.2.2 offset header and use the names to encode fields for MMIO writes or decode fields from MMIO reads.

The visible macro naming convention is:

- `DPCSSYS_CR3_*__<FIELD>__SHIFT` gives the field's least significant bit position.
- `DPCSSYS_CR3_*__<FIELD>_MASK` gives the already shifted bit mask.
- Most fields describe 16-bit register shapes. Masks commonly use `0x0000FFFFL` for full-register values, `0x000000FFL` plus `0x0000FF00L` for low-byte data with upper-byte reserved bits, and single-bit or packed multi-bit masks for control/status registers.
- Reserved fields are explicitly named, such as `RESERVED_15_10`, `RESERVED_15_8`, `RESERVED_15_4`, and `RESERVED_15_2`, so consumers can see the full bit layout even when the reserved bits should not be programmed.

Major register groups in this chunk are:

- `DPCSSYS_CR3_RAWAONLANE3_DIG_*` tail definitions for lane 3 always-on digital RX/TX calibration and control. This includes RX DCC calibration code readbacks for ICM/IDF/QCM/QDF banks 0 and 1, TX DCC bank address/data/control, MPLL bandgap control, signal-detect override/input, firmware MM/adaptation/calibration config, lane transceiver-mode override/input, RX signal-detect filter config, and TX DCC config.
- `DPCSSYS_CR3_RAWAONLANEX_DIG_*` generic lane definitions mirroring many lane 3 concepts. This group covers AFE ATT/CTLE IDAC offsets, RX adaptation IQ/FOM, DFE summer/phase/data/bypass/error offsets, DFE reference levels, RX phase adjust, MPLLA/MPLLB coarse tune, init power-up done status, adaptation ATT/VGA/CTLE/DFE tap fields, adaptation done flags, fast flags and fast flags 2, MPLL/common-cal status, `ADPT_CTL_0` through `ADPT_CTL_7`, MPLL disable, TX/RX override input, RX loss-of-signal mask, signal-detect filter control, stats, RX override output groups, signal-detect calibration/code fields, VREF/calibration codes, DCC calibration code fields, TX DCC control, firmware config, and lane mode/signal-detect config.
- `DPCSSYS_CR3_SUPX_DIG_*` supervisor digital definitions. These include ID code halves, reference-clock override inputs, MPLLA/MPLLB divided and HDMI clock overrides, MPLLA/MPLLB override inputs, spread-spectrum peak and step-size fields, charge-pump override inputs, supervisor override input/output, prescaler override, level override, debug, ASIC input mirrors, bandgap/charge-pump ASIC inputs, MPLL power-control override/status/timer/calibration/DAC fields for both MPLLA and MPLLB, SSC spread type, clock/reset power-up timing, RTUNE debug/config/status/set/stat/cal-code fields, analog override outputs, analog status, bandgap override output, and PMIX override outputs.
- `DPCSSYS_CR3_SUPX_ANA_*` analog supervisor definitions. These cover prescaler control, RTUNE control, bandgap registers, switch power measurement, MPLLA/MPLLB misc/override/ATB/control/reserved registers, and analog PLL control fields.
- `DPCSSYS_CR3_LANEX_DIG_ASIC_*` beginning definitions for the generic ASIC lane bridge. This includes lane override input, TX override input groups 0-4, TX override output, RX override input groups 0-6, RX equalization override inputs, RX override output, lane ASIC inputs, TX ASIC inputs/output, RX ASIC inputs, RX equalization ASIC inputs, RX CDR/VCO ASIC inputs, and RX ASIC output.

Representative field layouts visible here include:

- Low-byte `data` plus high-byte reserved registers for many analog offsets and code fields.
- Full 16-bit data registers for ID code, firmware MM/config/calibration data, DCC bank address/data, and PLL timer or DAC values.
- Value plus override-enable pairs, for example reference clock, PLL, lane, TX, RX, signal-detect, RTUNE, analog, and ASIC bridge override fields.
- Packed status fields such as adaptation done, calibration status, MPLL/RCAL status, supervisor override outputs, TX/RX acknowledgements, valid flags, and RX adaptation state.
- Multi-bit hardware controls such as `PSTATE`, `RATE`, `WIDTH`, `LANE_XCVR_MODE`, EQ ATT/VGA/CTLE/DFE taps, TX pre/main/post cursor values, PLL feedback/frac settings, SSC peak/stepsize, RTUNE thresholds, RX CDR/VCO load values, and termination/PWM controls.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order.

The implied consuming flow is:

1. DCN 3.1.5 resource code includes `dpcs/dpcs_4_2_2_offset.h` and `dpcs/dpcs_4_2_2_sh_mask.h`.
2. Display/DPCS register helper code chooses a register offset from the matching offset header.
3. Token-pasting or field-update helpers use the `__SHIFT` and `_MASK` macros from this file to compose, update, or extract individual bitfields.
4. The resulting MMIO access programs or observes DPCS CR3 lane RX/TX calibration, PLL/supervisor controls, analog RTUNE/bandgap state, and ASIC lane interface state.

Any runtime behavior change from this chunk is therefore indirect. If a shift or mask is wrong, code elsewhere can compile successfully but write the wrong field, preserve the wrong reserved bits, or decode hardware status incorrectly.

## State And Data Effects

This chunk owns no mutable software state and performs no reads or writes. Its constants describe hardware register state.

State represented by the macros includes:

- RX calibration and adaptation state: AFE/DFE offsets, adaptation IQ/FOM/ATT/VGA/CTLE/DFE tap values, adaptation done flags, signal-detect calibration and filter controls, DCC calibration codes, VREF/calibration codes, CDR/VCO controls, and RX override/status outputs.
- TX calibration and interface state: TX DCC bank address/data/control, TX DCC config, TX override input groups, TX ASIC input groups, TX pre/main/post cursors, TX async controls, TX power/disable/request/rate/width fields, and TX acknowledgement/status fields.
- PLL and supervisor state: MPLLA/MPLLB coarse tune, clock overrides, divided/HDMI clocks, PLL override inputs, SSC peak/stepsize/spread type, charge-pump fields, MPLL power-control override/status/timers/calibration/DAC output fields, clock/reset power-up timing, bandgap and analog status, and supervisor override input/output.
- Analog and tuning state: prescaler control, RTUNE control/config/status/set values, TX calibration code, bandgap controls, analog PLL misc/override/ATB/control/reserved fields, and PMIX override outputs.
- ASIC bridge state: lane loopback/transceiver controls, TX/RX request/reset/invert/data-enable/low-power/PSTATE/rate/width controls, RX termination/PWM controls, equalizer settings, CDR/SSC/alignment controls, and ACK/VALID/adaptation status outputs.

The repeated suffixes show a generated map of related hardware instances rather than independent software logic. `RAWAONLANE3` is lane-specific, `RAWAONLANEX` and `LANEX` are generic or indexed lane forms, and `SUPX` is a supervisor/PLL form. The macros do not define reset values, access permissions, legal enum values, or sequencing requirements.

## Dependencies

- The file has an outer include guard earlier in `dpcs_4_2_2_sh_mask.h`; this chunk itself has no local includes or preprocessor conditionals.
- The primary companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`, which supplies register addresses. This chunk supplies only field positions and masks.
- The visible include site is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`, which includes this header with `dcn_3_1_5_*` and `dpcs_4_2_2_*` generated headers for the DCN 3.1.5 resource stack.
- Consumers depend on AMDGPU/DC register access helpers and macro-token conventions outside this chunk. Those helpers are responsible for combining offsets, masks, and shifts into actual register reads/writes.
- The numeric values depend on the external ASIC register database or generator that produced this header. The generator metadata is not present in this slice.
- Neighboring DPCS revision headers such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_3_sh_mask.h` contain similar-looking CR3/DPCS register families, but they are separate ASIC contracts and should not be substituted without verification.

## Risks And Invariants

- Macro names are part of a compile-time API. Token-pasting users can fail to build if a register or field suffix changes, even when the numeric layout stays equivalent.
- Shift/mask pairs must remain coherent. For complete fields in this chunk, each mask should match the width implied by the field and its shift; the header provides no runtime validation.
- The start and end boundaries are incomplete register blocks. Chunk-local audits must not treat the missing first shift for `DPCSSYS_CR3_RAWAONLANE3_DIG_RX_DCC_CAL_ICM_CODE_0` or the missing masks for `DPCSSYS_CR3_LANEX_DIG_ASIC_RX_OVRD_IN_6` as standalone generation errors without checking adjacent chunks.
- Reserved masks are semantically important. Register write helpers should preserve or avoid reserved fields according to the hardware programming guide; the presence of reserved macros does not make those bits safe to write arbitrarily.
- Value/override-enable pairs are dense and easy to confuse. For example many `*_OVRD_IN` and `*_OVRD_OUT` registers interleave value fields with enable bits, so an off-by-one shift can turn an override on or off instead of changing the intended value.
- Repeated MPLLA/MPLLB and lane-specific/generic lane layouts are visually similar. Copying definitions across PLLs, lanes, or ASIC revisions can silently target the wrong hardware path.
- Most registers are 16-bit-shaped despite using C integer macros with `L` suffixes. Wider arithmetic in consumers is fine, but consumers must not infer that the hardware field width is wider than the mask.
- This generated header does not encode field access type. Status-looking fields such as ACK, VALID, CALIB_STS, MPLL lock/status, and adaptation done may be read-only, latched, or write-sensitive according to external hardware docs.

## Unresolved Cross-Chunk References

- Lines before 78711 contain the comment and first shift macro for `DPCSSYS_CR3_RAWAONLANE3_DIG_RX_DCC_CAL_ICM_CODE_0`; this chunk starts with the reserved shift and masks for that same register.
- Earlier chunks are needed to see the full `DPCSSYS_CR3_RAWAONLANE3` RX adaptation/calibration sequence leading into the DCC code fields shown here.
- Lines after 81104 contain the masks for `DPCSSYS_CR3_LANEX_DIG_ASIC_RX_OVRD_IN_6`, including `RX_PWM_CLK_SEL_MASK`, termination masks, `RX_TERM_CTL_MASK`, `RX_PWM_EN_MASK`, and reserved masks.
- Later chunks are needed for the remainder of the `DPCSSYS_CR3_LANEX` ASIC RX override and any subsequent CR3 lane/supervisor register families.
- Absolute register addresses, base-index data, and instance mappings are outside this file slice and require the matching DPCS 4.2.2 offset/header context.
- Hardware reset values, read/write permissions, valid enum values, and required programming order for PLL, RTUNE, signal-detect, DCC, and ASIC bridge fields remain unresolved without the generated metadata or hardware programming guide.
