# Chunk Research: chunk_2a345cfb148d_0046

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 111333-113705

## Scope

This chunk is a generated bitfield macro slice from the NBIO 6.1 shift/mask header. It contains only C preprocessor definitions and register-name comments for Synopsys/AMD `DWC_E12MP_PHY_X4_NS_X4_3` PCIe PHY lane registers. There are no structs, functions, enums, inline helpers, or executable statements.

The range starts inside the `LANE1_DIG_TX_PWRCTL_TX_PSTATE_P2` register group, at its mask definitions, and ends inside the `LANE2_DIG_RX_STAT_MATCH_CTL0` register group, before the matching masks for that register. Most of the chunk covers the end of lane 1 and the start/middle of lane 2:

- Lane 1 TX power timing and TX LBERT masks.
- Lane 1 RX power-state, RX VCO calibration, CDR/DPLL, adaptation, statistic, digital analog-override, and analog TX/RX control/status masks.
- Lane 2 digital ASIC override/input/output masks, TX/RX power-control masks, RX VCO/CDR/DPLL/adaptation masks, and the beginning of lane 2 RX statistic masks.

The visible slice has 2,142 `#define` lines and 231 register-comment anchors. It contains approximately balanced `__SHIFT` and `_MASK` constants, except where the requested range cuts through register groups at the beginning and end.

## APIs And Data Defined

The public API surface is a set of register-field macros named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The macros expose bit positions and bit masks for 16-bit register fields. Consumers combine these constants with the corresponding register offsets from `nbio_6_1_offset.h` and default values from `nbio_6_1_default.h` when programming NBIO/PCIe PHY registers.

Major visible register families include:

- `LANE1_DIG_TX_PWRCTL_*`: tail of TX P-state P2 masks, TX power-up timing fields, and TX LBERT pattern/error-control fields.
- `LANE1_DIG_RX_PWRCTL_*`: RX P-state P0/P0S/P1/P2 fields for LOS, AFE, clock regulator, dividers, DCC, deserializer, CDR, VCO reset/calibration, continuous calibration, and digital clock enable; plus RX power-up timing and control fields.
- `LANE1_DIG_RX_VCOCAL_*`: VCO calibration control, timing, and status fields including calibration reference selections, load/start bits, frequency bounds, done/fail indicators, and status readbacks.
- `LANE1_DIG_RX_CDR_*` and `LANE1_DIG_RX_DPLL_*`: CDR control/status and DPLL frequency/bound fields used for receive clock/data recovery behavior.
- `LANE1_DIG_RX_ADPTCTL_*`: adaptation configuration, reset, status, DFE tap status, slicer controls, VDAC offsets, error slicer levels, and DFE bypass offsets.
- `LANE1_DIG_RX_STAT_*`: statistic load, masks, pattern match controls, statistic/correlation controls, sample/count registers, and calibration comparison clock control.
- `LANE1_DIG_ANA_*` and `LANE1_ANA_*`: digital outputs that override analog TX/RX controls, TX termination/equalization controls, RX calibration and DAC selection, AFE/CTLE/scope/slicer controls, analog status readbacks, ATB measurement controls, power overrides, CDR/AFE controls, termination controls, and VREG/REGREF measurement selections.
- `LANE2_DIG_ASIC_*`: lane 2 ASIC-facing override and normal input/output register masks for TX, RX, RX equalization, CDR/VCO, loopback, power-state, rate, width, request/ack, EQ cursor, and adaptation signals.
- `LANE2_DIG_TX_PWRCTL_*`, `LANE2_DIG_RX_PWRCTL_*`, `LANE2_DIG_RX_VCOCAL_*`, `LANE2_DIG_RX_CDR_*`, `LANE2_DIG_RX_DPLL_*`, and `LANE2_DIG_RX_ADPTCTL_*`: lane 2 equivalents for the same PHY power, calibration, clock recovery, frequency, adaptation, slicer, VDAC, and status fields.
- `LANE2_DIG_RX_STAT_*`: the visible beginning of lane 2 RX statistic support, including `LD_VAL_1`, `DATA_MSK`, and partial `MATCH_CTL0` shift definitions.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow only indirectly through register access paths compiled elsewhere.

The typical consuming flow is:

1. A driver source includes `nbio_6_1_offset.h` and `nbio_6_1_sh_mask.h`.
2. Register helper macros or direct MMIO code select a register offset such as an `smnDWC_E12MP...` constant from the offset header.
3. The code uses the `__SHIFT` and `_MASK` macros from this header to compose, extract, or update individual hardware fields.
4. The resulting value is written to, or read from, the NBIO/PCIe PHY register through AMDGPU MMIO/SMN access helpers.

Within the visible chunk, control semantics are represented by field names rather than executable branches. Examples include enable bits (`*_EN`, `*_OVRD_EN`, `*_CLK_EN`), reset bits (`*_RST`, `*_RESET`), power-state selectors (`PSTATE`, `P0`, `P0S`, `P1`, `P2`), status/done/fail bits (`*_DONE`, `*_FAIL`, `*_LOCK`, `*_ACK`), and pattern/statistic controls (`LBERT`, `MATCH_CTL`, `STAT_CTL`).

## State And Data Effects

The chunk itself has no mutable software state and performs no reads or writes. Its constants define how other code interprets and modifies hardware state.

Hardware state covered by the visible fields includes:

- TX and RX PHY power sequencing: reference generator, VCM hold, clock enables, analog resets, serial/data enables, RX detect, LOS, AFE, deserializer, CDR, and VCO control.
- Power-up and calibration timing: wait/skip fields for TX/RX clock, VCM, VBOOST, RX detect, LOS, DCC, VREG, CDR, deserializer, VCO calibration, and related fast-path controls.
- RX VCO/CDR/DPLL state: calibration commands, frequency-tune settings, boundaries, lock/done/fail/status readbacks, and phase detector controls.
- Link BERT/test and statistic state: LBERT modes/patterns/error counters, pattern masks, statistic sample/count registers, correlation source controls, and calibration comparison clocks.
- Equalization and adaptation state: ATT/VGA/CTLE/DFE coefficients, adaptation thresholds, adaptation reset bits, DFE tap status, slicer levels, VDAC offsets, and bypass/error controls.
- Analog override and measurement state: TX/RX override outputs, termination/equalization override values, RX DAC/calibration controls, ATB measurement muxes, VREG/REGREF selection, analog status, and loopback/measurement controls.
- Lane 2 ASIC interface state: override input fields, normal ASIC input/output fields, TX/RX request/ack/status pins, EQ cursor controls, CDR/VCO input fields, loopback controls, and adaptation interface signals.

Because these are field masks, incorrect constants can corrupt adjacent bits in the same hardware register even if the selected register offset is correct.

## Dependencies

- Direct includes of this header appear in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v3_1.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c` include the matching `nbio_6_1_offset.h`; consumers may rely on both generated offset and mask headers through shared include layers.
- The companion offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h` provides the register addresses for the same `DWC_E12MP_PHY_X4_NS_X4_3_*` names.
- The companion default header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h` provides reset/default values for matching registers, including visible families such as lane 1 RX P-state registers and lane 2 ASIC override registers.
- Register access depends on AMDGPU NBIO, SMN, powerplay, and display helper code outside this chunk. This file supplies only symbolic field layout constants.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A one-bit shift or mask error can write the wrong PHY field while still compiling cleanly.
- Every complete field normally has a matching `__SHIFT` and `_MASK` macro under the same register prefix. This chunk intentionally violates that local pattern at the boundaries because it starts after some lane 1 P2 shift/mask fields and ends before lane 2 `RX_STAT_MATCH_CTL0` masks.
- Register-comment anchors define logical grouping. Moving a macro across groups or changing the prefix would break token-pasting users and make generated headers disagree with offset/default headers.
- Reserved masks such as `RESERVED_15_*` and `NC*` fields are visible throughout the chunk. Consumers should avoid blindly writing reserved bits unless preserving a documented default or read-modify-write value.
- Lane 1 and lane 2 blocks are structurally similar. Copy/paste edits that keep a lane 1 prefix with a lane 2 offset, or vice versa, would compile but target the wrong PHY lane.
- Analog override enable fields are high-risk because they can force hardware away from ASIC-controlled behavior. Examples include TX/RX override enables, calibration mux overrides, DFE/termination/slicer overrides, and RX/TX power overrides.
- The macros use `0x...L` integer constants. Type and width assumptions are inherited from C preprocessor consumers; sign extension is unlikely for these 16-bit masks but generated suffix consistency should be preserved.
- This is not a standalone C fragment. It relies on the full header context, include guards, earlier register groups, later register groups, and companion generated files.

## Unresolved Cross-Chunk References

- Lines before 111333 contain the beginning of `LANE1_DIG_TX_PWRCTL_TX_PSTATE_P2`, including its register comment and earlier `__SHIFT` and low-bit mask macros.
- Lines after 113705 contain the remaining `LANE2_DIG_RX_STAT_MATCH_CTL0` definitions, including masks for `PTTRN_MSK_CR1A_4_0`, `PTTRN_CR1A_4_0`, `DATA_MSK_19_16`, and `SCOPE_DLY`, plus the rest of lane 2 RX statistic groups and later lane/register families.
- Absolute register addresses for all visible field macros are outside this chunk in `nbio_6_1_offset.h`.
- Reset values and intended reserved-bit defaults are outside this chunk in `nbio_6_1_default.h`.
- The actual code paths that decide when to program these PHY fields are outside this generated header; this slice cannot determine policy for power transitions, calibration sequencing, BERT/stat collection, or analog override usage.
- The generator/source database for the NBIO 6.1 register map is not present here, so field meanings are inferred from generated names and grouping rather than validated against hardware documentation.
