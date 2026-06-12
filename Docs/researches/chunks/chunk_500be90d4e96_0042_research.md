# Chunk Research: chunk_500be90d4e96_0042

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 97760-100166

## Scope

This chunk is a generated AMD DPCS 4.2.0 shift/mask header slice. It contains only C preprocessor register-field constants and register-name comments; there are no functions, structs, enums, inline helpers, executable statements, or include guards in this range.

The requested span starts in the middle of the `DPCSSYS_CR4_RAWAONLANE3_DIG_DFE_ODD_REF_LVL` field group, continues through the rest of the `RAWAONLANE3` lane-3 receive/adaptation/calibration field map, repeats the same broad field family for generic `RAWAONLANEX`, then covers a large `SUPX` shared/supervisor block for reference clock, MPLL A/B, spread-spectrum, analog bandgap, RTUNE, power, and override/status fields. It ends in the middle of the generic `LANEX` ASIC TX override input register family at `DPCSSYS_CR4_LANEX_DIG_ASIC_TX_OVRD_IN_1`.

Within the requested range there are 2,110 `#define` lines: 1,058 `__SHIFT` definitions and 1,052 `_MASK` definitions, under 297 visible register-comment blocks. The shift/mask counts are intentionally unbalanced because the chunk boundaries split two register groups: the first two lines are masks for a group that begins before line 97760, and the last group has shifts plus only the first three masks before line 100166.

## APIs And Data Defined

- The public API is a generated macro table named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Consumers include this header alongside `dpcs_4_2_0_offset.h`; the offset header supplies `ix<REGISTER>` address/index macros, while this file supplies field positions and masks.
- The constants use integer literals with an `L` suffix. Most fields in this chunk describe 16-bit raw CR register fields with masks like `0x0000FFFFL`; some fields still use 32-bit-style masks such as `0xFFFF0000L` or `0x00008000L` depending on the register field width.
- `RAWAONLANE3` coverage includes RX phase adjustment, DFE VDAC/reference levels, MPLL coarse tune, startup/adaptation done flags, adaptation control words, fast flags, MPLL disable, signal-detect filtering/calibration, RX override outputs, DCC calibration codes, firmware configuration bits, lane transceiver mode, and TX DCC controls.
- `RAWAONLANEX` repeats the generic lane version of the same RX/adaptation/calibration surface. It includes additional early groups visible in this chunk such as `AFE_ATT_IDAC_OFST`, `AFE_CTLE_IDAC_OFST`, `RX_ADPT_IQ`, `RX_ADAPT_FOM`, DFE phase/ref-level offsets, then the same fast flags, override, signal-detect, DCC, firmware, and transceiver-mode fields.
- `SUPX` digital coverage includes ID code fields, reference-clock override input, MPLLA/MPLLB div/HDMI clock override input, MPLLA/MPLLB override input fields, SSC peak/step-size fields, charge-pump override fields, supervisor override input/output, level override/input, ASIC input mirrors, MPLLA/MPLLB power-control status/timers/calibration/DAC output, clock/reset power-up timing, RTUNE configuration/status/set values, and analog override outputs.
- `SUPX` analog coverage includes prescaler control, RTUNE control, bandgap controls, switch power measurement, MPLLA/MPLLB analog misc/override/ATB/control/reserved registers, PMIX controls, charge-pump settings, and analog status fields.
- The ending `LANEX` coverage begins the generic lane ASIC override block: `ASIC_LANE_OVRD_IN`, full `ASIC_TX_OVRD_IN_0`, and partial `ASIC_TX_OVRD_IN_1`.

These macros are data definitions rather than callable APIs. Their spelling is still ABI-like inside the driver because AMD register helper macros rely on exact token pasting of register names, field names, `__SHIFT`, and `_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is macro substitution.

The typical consuming flow is:

1. Display/DC resource code includes `dpcs_4_2_0_offset.h` and this matching `dpcs_4_2_0_sh_mask.h`.
2. Register helpers choose a DPCS register address or CR index from the offset header.
3. Field helpers paste the register and field tokens to locate the `__SHIFT` and `_MASK` constants from this file.
4. Read-modify-write code clears a field with `_MASK`, shifts a new value by `__SHIFT`, and writes the combined register value.
5. Read paths mask and shift hardware values back into logical field values.

The chunk therefore affects runtime behavior indirectly. A bad constant here would not create control-flow branches in this file, but it could make later PHY programming code touch the wrong hardware bit or misinterpret status.

## State And Data Effects

- The header itself has no mutable software state and no side effects.
- The constants describe mutable DPCS hardware state in CR4 raw always-on lane, generic lane, and supervisor PHY registers.
- RX state represented here includes signal-detect setup and results, LOS mask control, slicer controls, VGA/CTLE/ATT/DFE adaptation values, DFE tap readbacks, DCC calibration codes, VREF/IOFF/ICONST calibration values, RX IQ/phase-adjust values, and fast-adaptation status flags.
- TX state represented here includes TX/RX lane override inputs, TX DCC bank address/data/control/config, generic `LANEX` TX request/pstate/rate/width/MPLLB/data-enable overrides, and partial `ASIC_TX_OVRD_IN_1` fields for nyquist data, disable, beacon enable, transmit enable, main cursor, async driver, and VREG driver bypass override.
- Supervisor state represented here includes reference clock selection/status, MPLLA/MPLLB enable/reset/calibration/divider/SSC/PMIX controls, clock-gating and power-up timing, bandgap and RTUNE calibration controls, analog override outputs, ASIC input mirrors, and power-control state-machine/status bits.
- Many groups follow paired value/override-enable conventions, such as `*_OVRD_VAL` plus `*_OVRD_EN`, clock override value plus enable, and TX control value plus `*_OVRD_EN`. Consumers must program these pairs coherently for an override to be effective.
- Several groups expose readback/status rather than programmable controls, for example `*_STAT`, `*_ASIC_IN`, `*_OVRD_OUT`, `*_DONE`, `*_ACK`, `*_STATE`, calibration code, and analog status fields.

## Dependencies

- The direct companion address table is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`. For example, it defines offsets for `ixDPCSSYS_CR4_SUPX_DIG_RTUNE_CONFIG` at `0x8081`, `ixDPCSSYS_CR4_SUPX_DIG_ANA_MPLLA_OVRD_OUT_0` at `0x808c`, and `ixDPCSSYS_CR4_LANEX_DIG_ASIC_TX_OVRD_IN_1` at `0x9002`.
- In this tree, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes both `dpcs/dpcs_4_2_0_offset.h` and `dpcs/dpcs_4_2_0_sh_mask.h`.
- Related generated DPCS variants such as `dpcs_4_2_2_sh_mask.h` and `dpcs_4_2_3_sh_mask.h` contain matching register families with similar field names. Those files are useful for comparison but are separate ASIC/IP revisions.
- The chunk depends on AMD display register-helper conventions that construct field macro names by token pasting. Changing register prefixes such as `DPCSSYS_CR4_RAWAONLANE3`, `DPCSSYS_CR4_RAWAONLANEX`, `DPCSSYS_CR4_SUPX`, or `DPCSSYS_CR4_LANEX` would break those consumers.
- Hardware sequencing rules, firmware ownership, timing delays, polling behavior, and valid value encodings are outside this generated header. This chunk only records bit layout.

## Risks And Invariants

- The primary invariant is register database fidelity. Any wrong shift or mask can silently target the wrong PHY bit.
- `RAWAONLANE3` and `RAWAONLANEX` are distinct naming scopes. The former appears lane-specific, while the latter is a generic indexed lane surface. Consumers must not conflate the two when selecting offsets or indexed register access.
- `MPLLA` and `MPLLB` fields are heavily mirrored. Copying or editing generated constants across A/B blocks risks programming the wrong PLL path.
- Override controls are high risk because a value bit without its matching override-enable bit, or an enable without a sensible value, can leave the physical lane, PLL, reference clock, RTUNE, or analog control path in an unexpected mode.
- Status/readback fields must not be treated as normal writable controls unless the hardware specification says so. Names containing `STAT`, `ASIC_IN`, `OVRD_OUT`, `DONE`, `ACK`, `RESULT`, `STATE`, or calibration-code readbacks are especially likely to be read-only or hardware-owned.
- Reserved masks are explicitly named throughout the chunk. They document bit occupancy but not safe programmable state; consumers should preserve reserved bits in read-modify-write operations.
- The end boundary creates a local false mismatch for `DPCSSYS_CR4_LANEX_DIG_ASIC_TX_OVRD_IN_1`; complete validation must include lines after 100166 for the remaining masks.
- The start boundary creates another local false mismatch for `DPCSSYS_CR4_RAWAONLANE3_DIG_DFE_ODD_REF_LVL`; its comment and shifts occur before the requested range.

## Unresolved Cross-Chunk References

- Lines before 97760 contain the `DPCSSYS_CR4_RAWAONLANE3_DIG_DFE_ODD_REF_LVL` comment and `__SHIFT` definitions. This chunk starts only with its `data_MASK` and `RESERVED_15_8_MASK`.
- Earlier chunks are needed for the preceding `RAWAONLANE3` AFE/DFE setup fields such as DFE phase/ref-level groups that lead into this range.
- Lines after 100166 contain the remaining masks for `DPCSSYS_CR4_LANEX_DIG_ASIC_TX_OVRD_IN_1`, then continue with `ASIC_TX_OVRD_IN_2`, `ASIC_TX_OVRD_IN_3`, and later generic lane TX/RX override blocks.
- Later chunks are needed to see the rest of the generic `LANEX` register family and the file's closing section.
- The driver code that sequences these DPCS fields is outside this chunk, so legal ordering for MPLL power control, RTUNE calibration, bandgap setup, signal-detect calibration, lane adaptation, and TX override programming remains unresolved from this slice alone.
