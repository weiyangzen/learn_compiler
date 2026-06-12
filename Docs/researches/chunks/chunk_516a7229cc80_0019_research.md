# Chunk Research: chunk_516a7229cc80_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 43996-46361

## Scope

This chunk is part of a generated AMD NBIO 6.1 register shift/mask header. It does not define C functions, structs, enums, or executable control flow. Its API surface is preprocessor-only: register field macros named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, mostly for `DWC_E12MP_PHY_X4_NS_X4_0` PCIe/PHY lane registers.

The range starts inside `DWC_E12MP_PHY_X4_NS_X4_0_LANE1_ANA_TX_ALT_BUS` and continues through lane-1 analog TX/RX fields, most of lane-2 digital/analog PHY fields, and the beginning of lane-3 digital ASIC fields. It ends on the comment introducing `DWC_E12MP_PHY_X4_NS_X4_0_LANE3_DIG_ASIC_RX_EQ_ASIC_IN_1`, before that register's field macros.

## APIs and Exported Macros

The macros in this chunk are consumed by including `nbio_6_1_sh_mask.h`, typically alongside `nbio_6_1_offset.h` and sometimes `nbio_6_1_default.h`. In this repository those headers are included by AMDGPU/NBIO and power-management code such as `amdgpu/nbio_v6_1.c`, `amdgpu/mxgpu_ai.c`, `amdgpu/psp_v3_1.c`, and Vega powerplay include files. The specific PHY lane macros visible here appear primarily as generated register metadata; representative searches found matching default-value entries in `nbio_6_1_default.h` but no obvious direct in-tree runtime use for the sampled PHY-lane field names.

The exported macro groups in this line range include:

- Tail of lane-1 analog TX alternate bus: `LANE1_ANA_TX_ALT_BUS` mask macros for `jtag_data_reg` and reserved bits.
- Lane-1 analog TX control and measurement: `ANA_TX_ATB1`, `ANA_TX_ATB2`, `ANA_TX_VBOOST`, `ANA_TX_TERM_CODE_DN`, `ANA_TX_TERM_CODE_UP`, `ANA_TX_IBOOST_CODE`, `ANA_TX_OVRD_CLK`, and `ANA_TX_MISC`.
- Lane-1 analog RX control, measurement, and termination: `ANA_RX_ATB_IQSKEW`, `ANA_RX_DCC_OVRD`, `ANA_RX_PWR_CTRL1`, `ANA_RX_ATB_REGREF`, `ANA_RX_CDR_AFE`, `ANA_RX_PWR_CTRL2`, `ANA_RX_MISC_OVRD`, `ANA_RX_CAL_MUXA`, `ANA_RX_ATB_MEAS1`, `ANA_RX_ATB_MEAS2`, `ANA_RX_CAL_MUXB`, `ANA_RX_TERM`, `ANA_RX_SLC_CTRL`, and `ANA_RX_ATB_VREG`.
- Lane-2 digital ASIC override and ASIC-facing registers: `DIG_ASIC_LANE_OVRD_IN`, TX/RX override input/output registers, TX/RX ASIC input/output registers, RX EQ input registers, and RX CDR/VCO ASIC input/output registers.
- Lane-2 digital TX power control: `DIG_TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, power-up timing registers `TX_PWRUP_TIME_0` through `TX_PWRUP_TIME_3`, and `DIG_TX_LBERT_CTL`.
- Lane-2 digital RX power, VCO, CDR, DPLL, adaptation, and statistics: RX P-state fields, RX power-up timing/control, VCO calibration controls/timers/status, XAUI common mask, RX LBERT controls/errors, CDR control/status, DPLL frequency/bounds, `RX_ADPTCTL_ADPT_CFG_0` through `_9`, reset/config/status fields, DFE tap and slicer status/offset fields, statistic match/control/count registers, and calibration comparator clock control.
- Lane-2 digital-to-analog override/status registers: TX analog override, TX termination/equalization override outputs, RX analog control/power/VCO override outputs, RX calibration/DAC/scope/slicer/IQ signal controls, and analog status registers.
- Lane-2 analog TX/RX register mirror similar to lane 1: TX override/ATB/vboost/term/iboost/clock/misc fields, then RX ATB/DCC/power/regref/CDR/calibration/termination/slicer/vreg fields.
- Beginning of lane-3 digital ASIC register set: lane override, TX override, RX override, EQ override, TX/RX ASIC input/output fields, and the full `LANE3_DIG_ASIC_RX_EQ_ASIC_IN_0` macro set.

All fields in this chunk are 16-bit register slices with masks such as `0x0001L`, `0x00FEL`, `0x7FFFL`, or `0xFFFFL`. Shift values are hex constants matching the low bit position of the mask.

## Control Flow

There is no executable control flow in this chunk. The effective "flow" is data declaration order:

1. A comment names a register.
2. One or more `__SHIFT` macros define bit positions.
3. Corresponding `_MASK` macros define the field width and occupied bits.
4. The pattern repeats for the next register.

Runtime behavior is external: callers include this header and use the masks/shifts with MMIO or SMN register addresses from the companion offset header. This chunk therefore supplies bitfield contracts for register read/modify/write code but does not itself perform register access, validation, locking, or sequencing.

## State and Hardware Semantics

The state represented here is hardware register state for Synopsys/AMD `DWC_E12MP_PHY_X4_NS_X4_0` PHY lanes:

- Lane-1 analog state covers TX boost/current/termination/clocking and RX analog measurement, CDR/AFE, power, loopback, calibration mux, slicer, termination, and ATB/vreg observation paths.
- Lane-2 has the broadest coverage in this chunk. It includes ASIC-facing control state (`RESET`, `REQ`, `LPD`, `PSTATE`, `RATE`, `WIDTH`, `MPLLB_SEL`, `DETECT_RX_REQ`, `DISABLE`), override enable/ack state, TX/RX equalization values, VCO calibration counters/status, RX adaptation thresholds and gains, DFE tap status, statistic counters, and digital-to-analog override outputs.
- Lane-3 begins the same digital ASIC pattern as lane 2, including TX/RX override fields, TX/RX ASIC state, RX EQ override/input fields, and status output fields such as `ACK`, `LOS`, `VALID`, and `ADAPT_STS`.

Many fields named `RESERVED_*`, `NC*`, or `RESERVED_15_*` are explicitly exposed as masks. These are part of the generated register layout but should generally be preserved or written according to hardware documentation rather than treated as free software state.

## Dependencies

Primary dependencies are implicit companion generated headers:

- `nbio_6_1_offset.h` supplies the register addresses corresponding to these field names.
- `nbio_6_1_default.h` supplies default values for many of the same `smnDWC_E12MP_PHY_X4_NS_X4_0_*` registers.
- AMDGPU register helper macros elsewhere in the driver tree typically combine register addresses, masks, and shifts for MMIO/SMN access.

The chunk depends on the global include guard and license/header content at the top of `nbio_6_1_sh_mask.h`, outside this range. No local includes or conditional compilation appear in this chunk.

## Risks and Invariants

- Generated-name stability is critical. A single typo in a macro name, field suffix, or lane number would silently break downstream register code at compile time or cause callers to use the wrong lane/field.
- Shift/mask consistency is the main correctness invariant. For each field, the mask must align with the shift and field width. Examples include multi-bit fields such as `PSTATE`, `RATE`, `WIDTH`, `TX_MAIN_CURSOR`, `RX_VCO_LD_VAL`, DFE taps, adaptation thresholds, and statistic counters.
- Reserved-bit masks should not encourage indiscriminate writes. Callers doing read/modify/write must avoid changing reserved bits unless hardware documentation requires it.
- Lane duplication increases copy-generation risk. Lane-2 analog fields mirror lane-1 patterns, and lane-3 starts a mirror of lane-2 digital ASIC fields. Cross-lane differences such as override-enable fields versus plain ASIC input fields must remain intentional.
- Hardware power/training fields are high impact. Incorrect values for TX/RX P-state bits, VCO calibration, CDR/DPLL settings, equalization, or RX adaptation can affect link training, stability, signal integrity, or device bring-up.
- This header has no type safety. All safety depends on callers pairing the right address macro with the right field macros and preserving the correct 16-bit register semantics.

## Unresolved Cross-Chunk References

- The chunk starts at lines 43996-43997 with the last two mask definitions for `DWC_E12MP_PHY_X4_NS_X4_0_LANE1_ANA_TX_ALT_BUS`; that register's comment and preceding shift/mask definitions are in the previous chunk.
- The lane-1 sequence itself began before this chunk, so earlier lane-1 digital/analog context and any offset/default definitions must be resolved from adjacent chunks or companion headers.
- The chunk ends at line 46361 on the comment for `DWC_E12MP_PHY_X4_NS_X4_0_LANE3_DIG_ASIC_RX_EQ_ASIC_IN_1`; the field macros for that register and the rest of the lane-3 digital/analog register set continue in the next chunk.
- Register addresses, default values, and access semantics are not present here. They must be resolved from `nbio_6_1_offset.h`, `nbio_6_1_default.h`, and the AMDGPU code that performs register reads/writes.
