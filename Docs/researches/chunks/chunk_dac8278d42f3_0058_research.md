# Chunk Research: chunk_dac8278d42f3_0058

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 139457-141916

## Scope

This chunk is a generated-style slice of the DCN 4.1.0 shift/mask header. It defines preprocessor constants for register field bit positions and masks; there are no functions, structs, enums, storage objects, executable statements, or preprocessor conditionals in the requested range.

The range contains 2,133 `#define` lines across 328 visible register comment blocks: 1,070 `__SHIFT` constants and 1,063 `_MASK` constants. The slight mismatch is caused by chunk boundaries: the range starts after the first two shift macros for an already-open RAWAONLANE2 register and ends before the last masks of an already-open SUPX analog register.

## APIs And Data Defined

The exported API is the macro naming convention used by AMDGPU register access helpers:

- `DPCSSYS_CR3_*__<FIELD>__SHIFT`: bit index for a register field.
- `DPCSSYS_CR3_*__<FIELD>_MASK`: field mask for the same field.

Major register families in this range:

- Tail of `DPCSSYS_CR3_RAWAONLANE2_DIG_*`: lane-2 raw always-on lane digital field definitions for DFE phase/reference offsets, RX phase adjustment, DFE data/bypass/error offsets, IQ phase adjustment, MPLLA/MPLLB coarse tune, power-up done, RX adaptation values, fast path flags, slicer controls, common calibration status, TX/RX override inputs and outputs, LOS/sigdet filtering, DCC calibration and bank controls, firmware config, lane transceiver mode, TX/RX DCC, and bypass AC capacitor input.
- Full `DPCSSYS_CR3_RAWAONLANE3_DIG_*` block: the same per-lane digital surface for lane 3, including AFE ATT/CTLE offsets and RX adaptation/FOM registers that begin before this chunk for lane 2.
- Full `DPCSSYS_CR3_RAWAONLANEX_DIG_*` block: a lane-X alias or broadcast-style digital surface with the same field layout pattern as lanes 2 and 3.
- `DPCSSYS_CR3_SUPX_DIG_*`: supervisor digital fields for ID codes, refclk overrides, MPLLA/MPLLB divider and HDMI clock overrides, MPLL override inputs, SSC peak/stepsize programming, charge-pump and gearshift overrides, supervisor override input/output, prescaler override, level override, ASIC input/status mirrors, bandgap status, PMA version ID, and MPLL CP/GS ASIC inputs.
- `DPCSSYS_CR3_SUPX_ANA_*`: supervisor analog fields for prescaler, RTUNE, bandgap, switch power measurement, pre-regulator/VREF generation, charge-pump pre-regulator, MPLLAB miscellaneous controls, MPLLAB override controls, analog test bus selection, VREG controls, output clock controls, lock controls, and the beginning of MPLLAB control register 2.

Most individual registers are 16-bit field maps. Common field patterns include low-bit data fields such as `DATA`, `*_ADPT_VAL`, `*_CODE`, `*_REG`, or `*_IN`, paired with high-bit `RESERVED_*`/`NC*` masks. More complex registers expose multiple single-bit controls and packed small fields, especially `FAST_FLAGS`, `FAST_FLAGS_2`, `RX_OVRD_OUT_*`, `SUPX_DIG_*_OVRD_IN_*`, `SUPX_DIG_*_ASIC_IN_*`, and `SUPX_ANA_MPLLAB_*`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Finish the lane-2 RAWAON digital block that began before the range.
2. Define the complete lane-3 RAWAON digital block.
3. Define the complete lane-X RAWAON digital block.
4. Define the SUPX digital supervisor block.
5. Define the SUPX analog supervisor block through part of `DPCSSYS_CR3_SUPX_ANA_MPLLAB_CTR2`.

Runtime sequencing, polling, and conditional programming decisions are performed by driver code that includes this header and combines these field macros with matching register offset macros.

## State And Data Effects

This header chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver state, take locks, or issue I/O.

The constants indirectly affect hardware state when consumer code uses them to compose register values. The affected hardware surfaces include:

- DisplayPort/PHY receive lane adaptation and calibration state for RAWAON lanes 2, 3, and lane-X selection.
- DFE, AFE, CTLE, VGA, IQ, slicer, reference-level, phase-adjustment, and signal-detect programming.
- MPLLA/MPLLB power-up, coarse tune, clock override, SSC, charge-pump, gearshift, reset, lock, and output clock controls.
- Supervisor-level refclk, prescaler, bandgap, RTUNE, VREF, analog test bus, and ASIC input/status mirror fields.
- Fast startup/adaptation/calibration controls whose bit positions determine whether firmware or driver code bypasses or accelerates PHY bring-up steps.

Because this is a shift/mask header, consumers depend on the invariant that every field mask matches the bit layout of the corresponding offset macro in the paired DCN 4.1.0 offset header.

## Dependencies

Visible and inferred dependencies:

- Paired register offsets are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h` or an equivalent generated offset header for DCN 4.1.0.
- AMDGPU DCN display code includes generated ASIC register headers and uses these field macros through register helper macros that shift values and apply masks.
- The macro namespace is global after inclusion, so these names must remain unique for the selected ASIC family and synchronized with other generated DCN 4.1.0 headers.
- Hardware register database generation is an external dependency. The source tree shows the generated field layout, but not the silicon documentation or validation rules behind each bit.
- Correct use depends on consumer code knowing whether each field is writable control, read-only status, override enable, status mirror, reserved, or no-connect.

## Risks And Invariants

- Boundary risk: line 139457 starts with masks for `DPCSSYS_CR3_RAWAONLANE2_DIG_DFE_SUMMER_ODD_IDAC_OFST`; that register's comment and shift definitions are before this chunk.
- Boundary risk: line 141916 ends inside `DPCSSYS_CR3_SUPX_ANA_MPLLAB_CTR2`; several masks for that register continue after this chunk.
- Register fields are highly repetitive across RAWAONLANE2, RAWAONLANE3, and RAWAONLANEX. Copy/generation mistakes can be difficult to detect because the names differ mainly by lane number or lane-X alias while masks and shifts are often identical.
- Reserved and `NC` fields are explicitly named and masked. Driver code should preserve or avoid writing these bits unless hardware documentation requires a specific value.
- Several registers contain paired override-enable and override-value fields. Misaligned shifts or masks can invert control ownership between hardware/firmware and driver-written values.
- Status and control fields are interleaved in this range. Treating read-only status mirrors such as `*_ASIC_IN_*`, `*_OVRD_OUT`, calibration done/status, or ID-code fields as writable controls would be a consumer bug.
- Fast-flag and calibration fields influence PHY initialization and adaptation timing. Incorrect bit definitions can cause failed link bring-up, unstable signal detection, or incorrect RX/TX calibration behavior.
- SUPX analog fields include PLL, bandgap, VREG, charge-pump, and test-bus controls. Incorrect masks here may affect shared PHY resources rather than a single lane.

## Unresolved Cross-Chunk References

- The start of `DPCSSYS_CR3_RAWAONLANE2_DIG_DFE_SUMMER_ODD_IDAC_OFST`, including its comment and `DATA`/`RESERVED_15_8` shift macros, is before this chunk.
- Earlier RAWAONLANE2 fields such as AFE ATT/CTLE, RX adaptation IQ/FOM, and the beginning of DFE summer offset are before the requested range.
- The remaining masks for `DPCSSYS_CR3_SUPX_ANA_MPLLAB_CTR2` are after this chunk, along with later SUPX analog registers and the file-level trailer.
- The matching offset definitions for all visible registers are outside this chunk and are required to connect these field layouts to MMIO addresses.
- Consumer-side sequencing, locking, polling timeouts, and firmware ownership rules are not visible in this macro-only range.
