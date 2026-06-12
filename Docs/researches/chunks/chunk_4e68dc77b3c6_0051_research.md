# Chunk Research: chunk_4e68dc77b3c6_0051

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`

Line range: 123344-125899

## Scope

This chunk is a generated AMD DPCS 4.2.3 ASIC register bitfield header slice. It contains C preprocessor constants only: 2,113 `#define` entries, all ending in `__SHIFT`, across 444 register comment groups. There are no functions, structs, typedefs, inline helpers, executable statements, or local data objects.

The visible API surface is the set of `REGISTER__FIELD__SHIFT` macro names used by downstream AMDGPU register access code to position field values before combining them with masks from the companion mask section or adjacent generated headers. The slice covers:

- The tail of lane 2 analog RX transfer macros, beginning in the middle of `C20_PHY_CR1_LANE2_DIG_ANA_XF_RX_PWR_OVRD_OUT_0`.
- A broad lane 3 CR1 block: ASIC lane/TX/RX interface macros, TX and RX power/control/status/calibration/adaptation/statistic macros, and lane 3 analog TX/RX transfer macros.
- The start of raw lane 0 CR1 TX/RX PCS, firmware, IRQ, control, and PMA/PCS transfer macros, ending at `C20_PHY_CR1_RAWLANE0_DIG_RX_CTL_CDR_DET_STATUS`.

## APIs And Macro Surface

Every API symbol in this chunk follows the generated naming pattern:

- `C20_PHY_CR1_<BLOCK>__<FIELD>__SHIFT`: least-significant bit index for `<FIELD>` within the named register group.
- Register group comments of the form `//C20_PHY_CR1_...` delimit related bitfields but do not create C symbols.

No `__MASK` macros appear inside this line range. Consumers need matching mask definitions from other parts of this header or related generated files to safely compose or decode register values.

Major macro families visible in this chunk:

- `C20_PHY_CR1_LANE2_DIG_ANA_XF_RX_*`: lane 2 analog RX transfer fields for power override, signal detect calibration, VCO override, calibration DAC controls, AFE override inputs, scope/slicer/IQ controls, loopback, sample selection, termination, status, AFE status input, and RX analog CREG fields.
- `C20_PHY_CR1_LANE3_DIG_ASIC_*`: lane 3 ASIC-facing lane, TX, and RX input/output/override fields. These define override value/enable pairs for reset, invert, request, low-power detect, pstate, rate, width, equalization, signal detect, VCO, adaptation, termination, and lane mode.
- `C20_PHY_CR1_LANE3_DIG_TX_*`: lane 3 TX power-state, power-up timing, DCC, statistic, clock-align, LBERT, FIFO, and analog transfer fields. The analog TX transfer region includes TX output override fields, termination code controls, DCC calibration/control/data, EQ override/status fields, status in/out, and TX analog CREG fields.
- `C20_PHY_CR1_LANE3_DIG_RX_*`: lane 3 RX power-state and timing fields, VCO calibration controls/status, LBERT, CDR controls/status, DPLL frequency bounds, adaptation controls/status, DCC offsets, fast flags, statistic counters/match controls, IQC controls, and analog RX transfer fields.
- `C20_PHY_CR1_RAWLANE0_DIG_TX_*`: raw lane 0 TX PCS and firmware transfer fields, TX IRQ mask/enable/status/clear fields, TX control FSM/clock/term/power-done controls, MPLL restart calibration controls, and TX PMA transfer fields.
- `C20_PHY_CR1_RAWLANE0_DIG_RX_*`: raw lane 0 RX PCS and firmware transfer fields, RX IRQ mask/enable/status/clear fields, term/adaptation controls, PPM drift, and CDR detector status.

Representative field categories include:

- Override pairs: `*_OVRD_VAL` or function-specific value fields paired with `*_OVRD_EN`.
- Power-state programming: `P0`, `P0S`, `P1`, and `P2` TX/RX state fields controlling analog enable, clock enable, DFE, CDR, VCO reset/calibration, termination, and digital clocks.
- Calibration and adaptation: VCO calibration, DCC offset/calibration, slicer offsets, DFE tap status, adaptation mode/enable/reset/status, IQ calibration, and CDR/DPLL controls.
- Interrupt handling: IRQ mask, enable flags, latched status fields, and matching clear fields for TX and RX request/rate/reset/adaptation/margin/termination events.
- Status and counters: power state machine status, CDR status, VCO status, EQ/adaptation figures of merit, statistic match/count/sample controls, and firmware handshake outputs.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is the generated declaration order:

1. Finish a lane 2 analog RX transfer section that began before this chunk.
2. Define lane 3 CR1 blocks in a hardware-oriented order: ASIC lane/TX, TX power/stat/analog, ASIC RX, RX power/calibration/CDR/adaptation/stat/analog.
3. Transition into raw lane 0 CR1 TX/RX PCS and firmware-facing blocks, then IRQ/control fields.

Behavioral control flow is external: driver code selects a register address, uses these `__SHIFT` constants to pack or unpack bitfields, and writes or reads hardware through AMDGPU register helpers. This header itself has no branching, validation, or ordering guarantees beyond macro availability.

## State And Hardware Semantics

The state modeled by these macros is hardware register state, not C program state.

Lane 2 state visible at the start of the chunk is analog RX state: RX power override bits for CDR/deserializer/bleeder enable, signal detect calibration, VCO configuration/frequency tuning, RX calibration/DAC/rtrim controls, AFE tuning, slicer/scope/IQ controls, loopback and sample-selection controls, termination codes, status outputs, and analog CREG fields.

Lane 3 state is the dominant section. It includes:

- ASIC interface state for lane mode, serial and parallel loopback, TX/RX request/ack/reset/pstate/rate/width/LPD handshakes, signal detect, VCO, adaptation, equalization, and termination.
- TX state for P-state programming, power-up timing, TX DCC calibration, statistical capture, clock alignment, LBERT pattern/control, FIFO behavior, analog TX overrides, termination code strobes, EQ settings, and TX analog CREG trim/configuration.
- RX state for P-state programming, VCO calibration and status, LBERT error reporting, CDR and DPLL controls, adaptation configuration and status, DFE/slicer/DCC offsets, statistic/match counters, IQC controls, analog RX overrides, termination, status outputs, and RX analog CREG trim/configuration.

Raw lane 0 state at the end of the chunk represents a lower-level PCS/firmware interface:

- TX PCS overrides and inputs for reset, pstate, rate, width, request, low-power detect, data enable, loopback, termination, detect-RX request, MPLLB select, beacon, and lane mode.
- TX firmware handshake state for reset/req/ack, pstate/rate/width/LPD overrides, equalization direction fields, lane number, and power-up done.
- TX IRQ state for reset/rate/request, RX-to-TX parallel loopback enable/disable, RTUNE, TX termination control, and lane transceiver mode.
- TX PMA transfer state for lane and supervisor override/input/output signals and RTUNE controls.
- RX PCS/firmware/IRQ/control state for reset, request, pstate, rate, width, DFE bypass, adaptation request, delta IQ, ack, RX valid override, adaptation FOM/ack, TX pre/main/post direction, clock controls, margin IRQs, term code, adaptation mode/selection, PPM drift, and CDR detector status.

Most fields use 16-bit register positions, with many `RESERVED_15_*` fields marking unused upper portions. Multi-bit fields are implied by successive shift starts and by the companion masks outside this slice.

## Dependencies

The macros depend on generated hardware naming contracts rather than local C symbols:

- Companion register offset/address definitions are required to know which MMIO or indirect register each group names.
- Companion `__MASK` macros are required for safe field isolation; this chunk exposes only shift positions.
- AMDGPU register helper macros or functions elsewhere likely depend on the exact `REGISTER__FIELD__SHIFT` spelling to build `REG_SET`, `REG_GET`, or generated table entries.
- The lane-numbered blocks depend on structural duplication across lanes. Lane 3 names in this chunk likely align with lane 0, lane 1, and lane 2 definitions elsewhere, but the C preprocessor does not enforce cross-lane equivalence.
- IRQ status and clear fields depend on hardware semantics outside this header: writing a clear field, enabling a mask, or acknowledging firmware handshakes must follow the register programming sequence defined by the PHY firmware/hardware contract.

## Risks

- Boundary truncation at the start: the chunk begins inside `C20_PHY_CR1_LANE2_DIG_ANA_XF_RX_PWR_OVRD_OUT_0`; earlier fields and the register comment are outside this range.
- Boundary continuation at the end: `C20_PHY_CR1_RAWLANE0_DIG_RX_CTL_CDR_DET_STATUS` is complete, but the next raw lane 0 RX control groups continue after line 125899.
- This range contains only shift constants. Using a shift without the correct matching mask can leak bits into reserved or neighboring fields.
- Many override registers pair value bits with enable bits. Enabling an override with stale value bits, or setting a value without its enable, can silently produce unexpected PHY behavior.
- Reserved fields are exposed as named shifts. Driver code should preserve or write reserved bits only according to the generated mask and hardware sequence.
- Lane 3, lane 2, and raw lane 0 names are visually similar. Copying a field macro across lane/register families can compile but target the wrong hardware bit position or address.
- Some generated names appear typo-preserving or hardware-specific, such as `RX_P0_ANA_DESER_EN` versus `RX_ANA_DESERIAL_EN`, and `P0`-looking fields inside `RX_PSTATE_P2`. Consumers should not normalize these spellings without checking the generated source.
- IRQ status/clear fields are adjacent and similarly named. Confusing status with clear or mask/enable fields can drop interrupts or leave stale interrupt state.

## Unresolved Cross-Chunk References

- Previous chunk should contain the start of `C20_PHY_CR1_LANE2_DIG_ANA_XF_RX_PWR_OVRD_OUT_0`, including the group comment and shifts for `RX_ANA_AFE_EN`, VREG, clock, and other lower bits.
- Previous chunks likely contain earlier lane 2 digital ASIC/TX/RX and analog TX/RX definitions needed to compare lane 2 against the lane 3 block here.
- Next chunk should continue raw lane 0 RX control groups after `C20_PHY_CR1_RAWLANE0_DIG_RX_CTL_CDR_DET_STATUS`, beginning with subsequent `RAWLANE0_DIG_RX_CTL_*` fields.
- Other generated headers or later/earlier chunks are needed for the companion `__MASK` definitions and for the register offset/address macros that make these shift constants usable.
- Cross-lane consistency for lane 3 versus lane 0/1/2 cannot be fully established from this slice alone.
