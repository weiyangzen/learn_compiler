# Chunk Research: chunk_43e08a3f96eb_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 88217-90576

## Scope

This chunk is a generated DPCS 4.2.2 shift/mask header slice for `DPCSSYS_CR4` PHY lane registers. It contains only C preprocessor constants: register comment groups followed by generated `__SHIFT` and `_MASK` macros. There are no functions, structs, enums, storage objects, executable statements, include directives, or conditional compilation directives in this range.

The range starts inside `DPCSSYS_CR4_LANE1_ANA_TX_MISC1`, after the first shift fields for that register were defined in the previous chunk. It ends inside `DPCSSYS_CR4_LANE2_ANA_RX_ATB_REGREF`, after the first mask for that register; the remaining masks and later lane 2 analog RX ATB measurement fields continue after this chunk.

Visible content covers 218 register comment groups plus one opening split register, with 2,142 `#define` directives: 1,072 shift definitions and 1,070 mask definitions.

## APIs And Data Defined

- The public API surface is the generated macro namespace `DPCSSYS_CR4_*__<FIELD>__SHIFT` and `DPCSSYS_CR4_*__<FIELD>_MASK`.
- Each macro pair describes a field position and pre-shifted mask for an indexed DPCS register. The masks are written as hexadecimal constants with an `L` suffix and mostly describe 16-bit register layouts embedded in 32-bit C constants.
- These shift/mask macros are intended to be paired with generated address/index constants from `dpcs_4_2_2_offset.h`, such as `ixDPCSSYS_CR4_LANE2_DIG_ASIC_LANE_OVRD_IN` or `ixDPCSSYS_CR4_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_0`.
- Reserved and not-connected fields are represented explicitly with generated names such as `RESERVED_15_8`, `RESERVED_15_4`, `NC7`, and `NC7_0`. They document bit layout, not feature controls.

Major visible register families:

- Lane 1 analog tail: the end of `ANA_TX_MISC1`, complete `ANA_TX_MISC2`, `ANA_TX_MISC3`, TX reserved registers, RX clock/CDR/deserializer/slicer/power/squelch/calibration, RX ATB/regref/meas/force, and RX reserved fields.
- Lane 2 digital ASIC interface: lane override input, TX override input/output groups, RX override and EQ override groups, ASIC lane/TX/RX/EQ/CDR/VCO input/output observation groups, OCLA, and handshake/status fields such as `ACK`, `TX_ACK`, `DETRX_RESULT`, `ADAPT_STS`, and async data fields.
- Lane 2 TX power, DCC, and test controls: TX P-state groups for `P0`, `P0S`, `P1`, and `P2`; TX power-up timers; DCC CR-bank address/data; DCC DAC control/range/select/ack/address; TX clock alignment; and TX LBERT control.
- Lane 2 RX power, VCO, CDR, DPLL, adaptation, and statistics: RX P-states and timers, VCO calibration controls/timers/status, RX alignment and LBERT, CDR controls/status, DPLL frequency/bounds, adaptation configuration/status/reset/DAC controls, statistic load/mask/match/control/sample/counter/stop registers, and calibration comparator clock controls.
- Lane 2 digital-to-analog bridge: MPHY RX PWM/termination/stable-count controls, analog TX override and equalization outputs, TX/RX term-code overrides, RX control/power/VCO/calibration/DAC/AFE/CTLE/scope/slicer/IQ/phase/signal-change/status fields, signal detect overrides, and TX DCC/DAC override outputs.
- Lane 2 analog register views: TX measurement, power override, alternate bus, ATB, DCC DAC/control, termination, override clock, misc/reserved fields, and RX clock/CDR/deserializer/slicer/power/squelch/calibration fields through the beginning of `ANA_RX_ATB_REGREF`.

## Control Flow

There is no runtime control flow in this chunk. It is a flat compile-time table of symbolic constants.

The effective consuming flow is external:

1. AMD display code includes the matching DPCS offset header and this shift/mask header for the DPCS 4.2.2 register set.
2. Register helper macros select an indexed register address, usually via an `ixDPCSSYS_CR4_*` constant.
3. Field helpers combine the address with a generated `__SHIFT` and `_MASK` pair to pack values, extract read fields, or perform read-modify-write updates.
4. The resulting indexed-register or MMIO operation programs or observes PHY lane state.

Incorrect values here affect control flow only indirectly. A wrong shift moves a value into the wrong field, a wrong mask can preserve or overwrite unrelated bits, and a wrong generated prefix can make token-pasted consumers fail to compile or silently access the wrong CR instance, lane, or block.

## State And Data Effects

- The header does not mutate software state and performs no I/O by itself.
- The constants describe mutable CR4 lane hardware state for TX/RX power sequencing, resets, clocking, PLL/CDR/VCO behavior, RX adaptation, equalization, termination, DCC/DAC calibration, signal detect, loopback, LBERT, statistics, analog test-bus routing, and diagnostic observation.
- Many register groups follow value-plus-override-enable patterns, especially fields named `*_OVRD`, `*_OVRD_EN`, `ovrd_*`, `override_*`, `force_*`, or paired override input/output groups. The macros do not enforce the required order for writing the value and enabling the override.
- P-state groups encode power-domain state for analog reference generation, clock/data enablement, resets, serializer/deserializer enablement, RX detect, DCC compensation calibration, loopback, and PHY sub-block power-down behavior.
- Status and counter groups such as `*_STAT_*`, `*_CNT_*`, `*_ACK`, `*_DONE`, `*_ERR`, `*_ASIC_IN`, `*_ASIC_OUT`, and `*_OVRD_OUT` are likely observe/read paths, while override, reset, calibration, DAC/DCC, timing, and P-state groups are likely write/update paths. Access permissions and sticky/self-clearing behavior are not encoded in this generated header.

## Dependencies

- The direct include site found in this tree is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`, which includes both `dpcs/dpcs_4_2_2_offset.h` and `dpcs/dpcs_4_2_2_sh_mask.h`.
- The paired address/index definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`.
- Runtime use depends on AMD display register helper infrastructure that token-pastes register and field names, applies masks/shifts, and performs indexed-register access.
- Semantic validation depends on the hardware register database or generator that produced this file. This chunk provides names, shifts, and masks only; it does not include reset values, access type, legal value ranges, timing requirements, or programming recipes.

## Risks And Invariants

- Numeric fidelity is the main invariant. These generated constants are hardware ABI data, so a one-bit error can silently misprogram PHY state.
- Most fields should appear as a matched `__SHIFT` and `_MASK` pair with identical register and field prefixes. The apparent pair imbalance in this chunk is due to split boundary registers.
- Topology prefixes are part of the contract. Confusing `LANE1` with `LANE2`, `DIG` with `ANA`, TX with RX, or CR4 with another CR instance can compile if a similarly named symbol exists but affect the wrong hardware block.
- Reserved and `NC*` masks should be preserved by consumers unless external hardware documentation explicitly allows writing them. Several reserved fields cover high bits or gaps adjacent to live controls.
- Override, reset, power, calibration, DPLL/CDR/VCO, adaptation, DAC/DCC, signal-detect, and analog test-bus fields are risk-sensitive because they can affect link bring-up, signal integrity, training, and power sequencing.
- Status/counter fields and write-control fields use the same macro style. Callers must know external register semantics before deciding whether a field is read-only, sticky, write-one, self-clearing, or ordinary read/write.
- The file is generated and very large. Manual edits risk divergence from the paired offset header, sibling DPCS revisions, and the silicon register source.

## Unresolved Cross-Chunk References

- Lines before 88217 contain the comment and early shift definitions for `DPCSSYS_CR4_LANE1_ANA_TX_MISC1`, including fields such as `meas_atb_cal_clk_align`, `ovrd_dcc_dac_ctrl_range`, `dcc_dac_ctrl_range_reg`, `ovrd_vref_sel`, and `vref_sel_reg`.
- Lines after 90576 contain the remaining masks for `DPCSSYS_CR4_LANE2_ANA_RX_ATB_REGREF` and the following lane 2 analog RX ATB measurement groups.
- Register address definitions are outside this chunk in the matching DPCS offset header.
- Runtime programming sequences for lane power states, TX/RX resets, DCC/DAC calibration, RX VCO/CDR/DPLL setup, adaptation, statistics collection, analog overrides, signal detect, loopback, and ATB measurement are implemented outside this generated header.
- Access permissions, reset values, valid encodings for multi-bit fields, reserved-bit policy, and cross-lane duplication rules are not visible in this chunk.
