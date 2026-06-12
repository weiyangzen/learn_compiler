# Chunk Research: chunk_9d2f3349da5d_0019

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 42975-45359

## Scope

This chunk is a generated AMD DPCS 4.2.2 register bitfield header segment. It contains C preprocessor constants only: register field `__SHIFT` values and matching `_MASK` values for DPCS CR1 lane registers and the start of DPCS CR2 supervisor registers. There are no functions, types, storage definitions, or executable statements in this line range.

The range covers 2,128 `#define` entries: 1,066 shift constants and 1,062 mask constants. It starts inside the `DPCSSYS_CR1_LANEX_DIG_ANA_RX_DAC_CTRL` block and ends inside the `DPCSSYS_CR2_SUP_ANA_MPLLA_CTR1` block, so both boundary register definitions are incomplete within this chunk.

## APIs and Interfaces

The public interface is the macro namespace exported by this header. Consumers use these macros with corresponding register offset macros from sibling ASIC register headers to construct field values and extract field values from MMIO register reads.

The naming convention is consistent across the chunk:

- `DPCSSYS_CR1_LANEX_*__FIELD__SHIFT` gives the bit offset for a field in a CR1 lane register.
- `DPCSSYS_CR1_LANEX_*__FIELD_MASK` gives the already-shifted mask for that field.
- `DPCSSYS_CR1_RAWLANEX_*` exposes raw lane digital PCS, FSM, IRQ, PMA, TX control, RX control, and ATE-facing fields.
- `DPCSSYS_CR2_SUP_*` exposes CR2 supervisor digital and analog fields, including reference clocks, MPLLA/MPLLB, spread-spectrum, charge pump, prescaler, level, bandgap, and analog test/control fields.

The macros are data constants, not helper APIs. Typical downstream use is expected to be of the form `(value << FIELD__SHIFT) & FIELD_MASK`, `REG_SET_FIELD`, or `REG_GET_FIELD` style helpers in AMDGPU/DC code. The chunk itself does not define those helpers.

## Register Groups Covered

CR1 digital analog receive/transmit field groups include:

- `DPCSSYS_CR1_LANEX_DIG_ANA_RX_DAC_CTRL*`, `RX_AFE_ATT_VGA`, `RX_AFE_CTLE`, `RX_SCOPE`, `RX_SLICER_CTRL`, IQ phase/sense controls, calibration update enables, analog status, RX termination override, MPHY override, signal-detect override, TX DCC DAC override, and TX override output fields.
- `DPCSSYS_CR1_LANEX_ANA_TX_*` analog TX fields for override measurement, power override, alternate bus, analog test bus controls, DCC DAC/control, termination code/control, override clock, and miscellaneous/reserved TX registers.
- `DPCSSYS_CR1_LANEX_ANA_RX_*` analog RX fields for clocks, CDR/deserializer, slicer control, power control, signal detect, calibration, analog test bus measurement/reference controls, and reserved RX registers.

CR1 raw lane digital field groups include:

- Raw memory placeholders for ROM/RAM common block fields.
- PCS transfer interface fields for TX/RX override inputs and outputs, PCS input/output state, RX adaptation acknowledgement/FOM, directed TX pre/main/post cursor requests, lane number, ATE override input, RX equalization overrides, termination control, and RX phase-2 calibration.
- FSM fields for override control, memory/status monitors, fast-path RX calibration/adaptation stages, MPLL/RCAL status, fast flags, CR lock, TX DCC flags/status, OCLA, TX EQ update, and RX IQ phase offset.
- IRQ fields for reset/request/rate/pstate/adaptation/phase-calibration/lane loopback/DCC/TX events, matching clear registers, and interrupt masks.
- PMA transfer interface fields for lane and supervisor overrides, TX/RX PMA override/status, MPHY override, RX adaptation override output, and lane rtune control.
- TX/RX control fields for FSM control, clock control, DCC continuous status, OCLA/UPCS OCLA, LOS mask, data-enable override, off-cancellation status, and adaptation status.
- Additional ATE-specific PCS override fields and master MPLL loop controls near the end of CR1.

CR2 supervisor field groups begin after `addressBlock: dpcssys_cr2_rdpcstxcrind`:

- Identification fields: `IDCODE_LO` and `IDCODE_HI`.
- Reference-clock override input fields and MPLLA/MPLLB divided/HDMI clock override inputs.
- MPLLA/MPLLB override input registers, spread-spectrum peak/step-size registers, and charge-pump override fields, including gear-shift variants.
- Supervisor override input/output, prescaler override, level override, debug, and ASIC input mirror fields.
- MPLLA/MPLLB ASIC input mirrors and clock ASIC input fields.
- Supervisor ASIC, level ASIC, bandgap ASIC, and MPLLA/MPLLB charge-pump ASIC input fields.
- Analog supervisor fields for prescaler, rtune, bandgap controls, switch power measurement, MPLLA miscellaneous control, MPLLA override, and MPLLA analog test bus.

## Control Flow

There is no runtime control flow in this chunk. The only ordering requirement is preprocessor inclusion order: the macros become available after this header is included.

The apparent flow in the file is register-map order. Each register comment is followed by one or more `__SHIFT` definitions and corresponding `_MASK` definitions. Consumers must pair the field shift and mask from the same register field; the header does not enforce this pairing.

## State and Data

No mutable C state is declared or changed. The chunk contributes compile-time numeric constants.

Most masks are 16-bit register field masks, commonly ending in `L` and using values such as `0x00000001L`, `0x000000FFL`, or `0x0000FF00L`. Some fields span multi-bit ranges, while many override/status/clear fields are single-bit. Reserved fields are also defined with shifts and masks, which lets generated code preserve full register layout but creates a risk if handwritten code writes reserved bits.

The state represented by these constants is hardware state external to this file:

- Analog RX/TX calibration and override state.
- Signal detect, termination, DCC, PLL, spread-spectrum, clock, prescaler, bandgap, and rtune state.
- Raw PCS/PMA/FSM/IRQ status and control state.
- ATE and debug/test bus selection state.

## Dependencies

This chunk depends on the rest of `dpcs_4_2_2_sh_mask.h` for adjacent register field definitions and include guards. It also depends conceptually on sibling generated headers in the AMD ASIC register tree that provide register addresses/offsets for the same `DPCSSYS_*` register names.

Downstream dependencies are expected to include AMDGPU/DC register helper macros that know how to apply these masks and shifts to register values. This chunk does not include those helper definitions and does not identify access semantics such as read-only, write-one-to-clear, self-clearing, or reserved-bit write policy beyond field names.

The register names imply coupling to DPCS 4.2.2 hardware blocks:

- CR1 lane analog/digital interfaces.
- CR1 raw lane PCS/PMA/FSM/IRQ/TX/RX/ATE interfaces.
- CR2 supervisor digital/analog and MPLLA/MPLLB interfaces.

## Risks and Notes

The largest practical risk is misuse of generated bit constants. Since all macros are plain preprocessor symbols, the compiler cannot prevent mixing a shift from one register with a mask from another register, using a CR1 macro with a CR2 register offset, or writing reserved fields.

Several fields are named as override enables, IRQ clear bits, self-clear disable bits, status bits, and ASIC input mirrors. Those names imply different read/write semantics, but the header only exposes bit positions. Correct behavior depends on hardware documentation or higher-level driver code preserving these semantics.

Boundary risk exists because the chunk starts after the first shift in `DPCSSYS_CR1_LANEX_DIG_ANA_RX_DAC_CTRL`; line 42974 defines `RX_ANA_CAL_DAC_CTRL__SHIFT` outside this chunk, while lines 42975-42977 provide the reserved shift and masks. Any merged documentation should include the preceding line to describe the full register block.

The chunk also ends before `DPCSSYS_CR2_SUP_ANA_MPLLA_CTR1` is complete. Lines 45358-45359 define only `ctr_icp_int__SHIFT` and `ctr_vref_en__SHIFT`; the remaining shifts and masks continue after the requested range. Any consumer relying on the chunk report alone should treat `MPLLA_CTR1` as incomplete here.

Generated naming includes hardware-specific spellings such as `TRESH` and `tunning`. These should not be normalized in code references because downstream source must match the generated macro names exactly.

## Unresolved Cross-Chunk References

- Previous chunk: completes the preceding `DPCSSYS_CR1_LANEX_DIG_ANA_RX_CAL` register and contains the missing `DPCSSYS_CR1_LANEX_DIG_ANA_RX_DAC_CTRL__RX_ANA_CAL_DAC_CTRL__SHIFT` line before this range.
- Next chunk: completes `DPCSSYS_CR2_SUP_ANA_MPLLA_CTR1` with the remaining shifts and all masks, then likely continues through further MPLLA analog supervisor controls.
- Sibling generated address headers are required to map these field masks to concrete register offsets.
- Driver code using `REG_SET_FIELD`, `REG_GET_FIELD`, or equivalent AMD helpers is outside this chunk and is needed to determine live control-flow usage and access semantics.
