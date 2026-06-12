# Chunk Research: chunk_a709841f9853_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 98385-100865

## Scope

This chunk is a middle slice of the generated DCN 4.1.0 shift/mask header. It contains only C preprocessor definitions for DPCSSYS CR1 register bitfields: each register comment is followed by `__SHIFT` and `__MASK` macros for that register's fields.

The range starts in the `DPCSSYS_CR1_RAWAONLANE1_DIG_*` block at `DPCSSYS_CR1_RAWAONLANE1_DIG_DFE_PHASE_ODD_VDAC_OFST` and continues through the end of the lane-1 block. It then defines complete repeated field-mask blocks for `RAWAONLANE2`, `RAWAONLANE3`, and `RAWAONLANEX`. The final section starts the `DPCSSYS_CR1_SUPX_DIG_*` supervisor/PLL block, covering ID code, reference clock, MPLLA/MPLLB override, SSC, charge pump, prescaler, supervisor override/status, level override, and the beginning of MPLLA ASIC input fields. The chunk ends mid-register after the first three shift definitions for `DPCSSYS_CR1_SUPX_DIG_MPLLA_ASIC_IN_2`.

There are no structs, enums, functions, inline helpers, include directives, or executable statements in this range. The visible content is 368 register-comment anchors and 2,113 `#define` directives.

## APIs And Data Defined

- The public API surface is generated macros named `DPCSSYS_CR1_<block>_<register>__<field>__SHIFT` and `DPCSSYS_CR1_<block>_<register>__<field>_MASK`.
- `__SHIFT` macros provide the low bit position for a field, while `_MASK` macros provide the bit mask used by register read/modify/write helpers.
- Most visible registers are 16-bit DPCS-like fields with masks ending in `L`, commonly splitting payload bits from `RESERVED_*` fields.
- The RAWAONLANE blocks repeat the same logical fields per lane: AFE offsets, RX adaptation results, DFE tap/reference/VDAC offsets, phase adjustment, IQ adjustment, MPLL coarse tune, power-up/adaptation-done status, fast flags, slicer controls, common calibration status, adaptation control words, TX/RX overrides, signal-detect controls, DCC calibration, firmware configuration, lane transceiver mode, and TX/RX DCC controls.
- The chunk starts after the first few `RAWAONLANE1` registers, so lane 1 is only partially visible here. `RAWAONLANE2`, `RAWAONLANE3`, and `RAWAONLANEX` are visible from `DIG_AFE_ATT_IDAC_OFST` through `DIG_TX_RX_DCC_BYP_AC_CAP_IN`.
- `RAWAONLANEX` appears to be a lane-generic or broadcast-style version of the repeated lane field layout, with the same field names and mask widths as the numbered lane blocks.
- The `SUPX` block defines field masks for shared supervisor and clocking registers: IDCODE low/high, reference clock override, MPLLA/MPLLB div and HDMI clock overrides, MPLLA/MPLLB PLL override inputs, spread-spectrum peak/step-size split registers, fractional-N quotient/remainder/denominator fields, charge pump override fields, supervisor override input/output, prescaler controls, level override, and the start of MPLLA ASIC input registers.

Notable field patterns include:

- Simple payload/reserved registers, such as many `*_VDAC_OFST`, `*_REF_LVL`, `*_COARSE_TUNE`, and calibration code registers, use `DATA`, `VAL`, or named payload fields at shift `0x0` plus upper reserved bits.
- RX adaptation exposes wider named values: `ATT_ADPT_VAL`, `VGA_ADPT_VAL`, `CTLE_BOOST_ADPT_VAL`, `CTLE_POLE_ADPT_VAL`, and `DFE_TAP*_ADPT_VAL`.
- `DIG_FAST_FLAGS` packs many one-bit acceleration/bypass flags for RX startup, adaptation, AFE/DFE calibration, reference-level/IQ calibration, TX common mode, RX detect, power-up, VCO wait, and VCO calibration.
- `DIG_FAST_FLAGS_2` extends this with additional fast-path flags such as CTLE/mixer/VGA DCC, slicer offset, rate change, lane enable, and adaptation-mode related fields.
- `DIG_TXRX_OVRD_IN`, `DIG_RX_OVRD_OUT_*`, `DIG_SIGDET_OUT_OVRD`, and related signal-detect fields provide override-enable/data pairs that likely affect or observe lane bring-up and detection behavior.
- `SUPX` MPLLA/MPLLB override registers define enable, divider, V2I, standby, VCO frequency, calibration, fractional-N, clock-sync, SSC, PMIX, word-divide, and charge-pump fields for shared PLL programming.

## Control Flow

There is no runtime control flow in this chunk. These macros affect behavior only when included by AMD display/DCN code and expanded into register operations.

The typical consuming flow is:

1. DCN 4.1.0 implementation code includes `dcn_4_1_0_offset.h` and this matching `dcn_4_1_0_sh_mask.h`.
2. Register-table macros select an offset macro for a register and these field macros for the fields within that register.
3. Register helpers combine masks and shifts to pack, extract, or update hardware bitfields.
4. The resulting MMIO or indexed-register operations program display PHY lane calibration, RX adaptation, signal detection, DCC, PLL, supervisor, and clocking state.

Because this is a generated bitfield contract, control-flow impact is indirect but high leverage: a wrong shift or mask can make otherwise correct driver code set the wrong bit, preserve the wrong reserved bits, or misread a status field.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- Its constants are compile-time data used to access hardware register state.
- Hardware state represented in the RAWAONLANE portions includes per-lane analog front-end offsets, DFE and CTLE adaptation values, RX phase/IQ settings, slicer controls, calibration-complete and common-calibration status, signal-detect filtering/calibration, lane transceiver mode, firmware-managed adaptation/calibration configuration, and DCC controls.
- Hardware state represented in the SUPX portion includes shared reference-clock selection, MPLLA/MPLLB divider and HDMI clock controls, spread-spectrum parameters, fractional-N PLL parameters, PLL charge-pump settings, supervisor override handshakes, prescaler tuning, reference clock detection, VREF and TX swing controls, and MPLLA ASIC input status/configuration.
- Reserved fields are explicitly named and masked. Consumers must normally preserve reserved bits during read/modify/write operations unless hardware documentation says otherwise.
- Some fields are status-like or handshake-like (`*_DONE`, `*_STATUS`, `*_ACK`, `*_STATE`, `*_RESULT`), while others are override or configuration fields (`*_OVRD_*`, `*_EN`, `*_REQ`, `*_CODE`, `*_DIV`, `*_SEL`). The header does not encode access direction; that comes from hardware documentation and consuming code.

## Dependencies

- DCN 4.1.0 display code includes this header with the matching offset header in files such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, and DCN 4.0.1 GPIO helper files.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk defines field positions and masks, not register addresses.
- Closely related DPCS generated headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/` expose corresponding `ixDPCSSYS_CR1_*` register offsets and related masks for DPCS revisions.
- Runtime access depends on AMD display register helpers and token-pasting macros that expect exact generated names, including the double-underscore field separator and `__SHIFT`/`_MASK` suffixes.
- Field semantics and allowed programming sequences are external to this header and live in consuming DCN/DPCS code, hardware documentation, or the generator database.

## Risks And Invariants

- Numeric fidelity is the central invariant. Changing a mask or shift can silently corrupt PHY, PLL, signal-detect, calibration, or supervisor programming while leaving C compilation intact.
- The repeated RAWAONLANE blocks must remain layout-compatible across lanes unless the ASIC register database intentionally says otherwise. Copy/paste or generation drift between lane 2, lane 3, and lane X would be difficult to catch from type checking alone.
- The chunk starts inside the lane-1 block, so lane-1 completeness cannot be validated locally. Earlier lane-1 registers belong to the previous chunk.
- The chunk ends inside `DPCSSYS_CR1_SUPX_DIG_MPLLA_ASIC_IN_2`; local validators must treat the missing remaining shifts and masks for that register as a cross-chunk continuation, not as a malformed register definition.
- Reserved masks are part of the hardware contract. Consumers that use masks too broadly can write reserved bits; consumers that use masks too narrowly can fail to update intended fields.
- Several registers use paired override-data and override-enable fields. A wrong shift/mask pairing can produce subtle failures where the value is written but the override is not enabled, or vice versa.
- Multi-register values are split across low/high registers, such as SSC peak and step-size fields. Consumers must assemble/disassemble these fields consistently with the visible masks.
- PLL and supervisor fields are shared resources rather than per-lane-only controls. Incorrect writes can affect multiple lanes or link clocks.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `RAWAONLANE1`, including the missing lane-1 register definitions before `DPCSSYS_CR1_RAWAONLANE1_DIG_DFE_PHASE_ODD_VDAC_OFST`.
- The following chunk contains the remainder of `DPCSSYS_CR1_SUPX_DIG_MPLLA_ASIC_IN_2`, later SUPX registers, and eventually the rest of the generated header.
- Register addresses for all fields require the matching offset headers, especially `dcn_4_1_0_offset.h` and related DPCS offset headers.
- Access direction, reset values, legal values, and sequencing constraints are not visible in this shift/mask chunk.
- Actual runtime users and the register-table macro expansions must be checked in DCN 4.1.0 resource, DMUB, IRQ, clock manager, GPIO, link/PHY, and DPCS code to determine which of these fields are actively programmed on this platform.
