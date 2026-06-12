# Chunk Research: chunk_f1e18f00774e_0073

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 175739-178196

## Scope

This chunk is a generated C preprocessor register field map for AMD DCN 3.2 C20 PHY CR3 lane registers. It contains no executable C, functions, structs, enums, or inline logic. The visible API is entirely macro definitions for field shifts and masks, following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Within the requested range there are 2,102 `#define` lines: 1,051 shift macros and 1,051 matching mask macros. The macros describe mostly 16-bit register fields, with many `RESERVED_*` masks that should be preserved by read-modify-write users.

## API Surface

The chunk covers several register families under `C20_PHY_CR3_RAWLANE3`:

- TX PCS transfer interface registers beginning at line 175739: lane override/input fields, reset/req handshakes, pstate/LPD/data/invert/clock/beacon/MPLL controls, DETRX, deskew, recalibration skip/force controls, context selection, ACK/DETRX output fields, and TX PCS context configuration fields such as rate, width, MPLLB select, VREG/VBOOST, IBOOST, driver enable, margining, and TX common-mode parameters.
- TX firmware transfer and interrupt control registers from line 175935 through 176192: firmware override/input/output fields, lane number, reset return request, interrupt masks/enables, individual TX IRQ status and clear registers, FSM control, clock select, off-channel continuous status, rate IRQ ACK, term code, firmware power-up done, and MPLLA/MPLLB restore-calibration enables.
- TX PMA transfer registers from line 176197 through 176267: lane MPLLA/MPLLB input/output override controls, RX-to-TX parallel loopback override, supervisor MPLL state, TX request/reset override output, ACK input, and RTUNE request/ack controls.
- RX PCS transfer registers from line 176272 through 176491: reset/req overrides, pstate/LPD/data/invert/CDR SSC/adaptation controls, margin IQ and VDAC controls, recalibration controls, loopback select, context selection, ACK output, RX equalization context configuration, DFE reference/boost/tap controls, and rate/width/VCO frequency fields.
- RX firmware transfer and interrupt control registers from line 176492 through 176775: RX firmware override/input/output fields, adaptation ACK/FOM, TX pre/main/post direction outputs, clock control, interrupt masks/enables, RX reset/req/rate/pstate/adaptation IRQs, RX term control IRQs, and RX margining IRQ status/clear registers.
- RX control/status registers from line 176780 through 176985: term code, off-channel/adaptation continuous status, adaptation mode/select, PPM drift, CDR detect status, PMA miscellaneous controls, adaptation FOM/reference-error/IQ readbacks, phase adjust maps, margin deltas/status/errors, RX FSM IRQ enables, rate IRQ ACK, IQ code read/write registers, phase update enable, and RX PMA request/reset/ACK override fields.
- Digital FSM controls from line 176992 through 177372: FSM override jump address/control, jump bank, auto reset mask, breakpoints, memory address monitor, status monitor, firmware stage/scratch registers, CR lock, fast-path flags, numerous skip controls for TX/RX calibration/adaptation phases, and RX calibration done status.
- Always-on raw-lane registers under `C20_PHY_CR3_RAWLANEAON0` from line 177377 onward: TX firmware state bits, SRAM recovery controls, CCA counters, TX startup/continuous algorithm skip controls, TX fast flags, TX high-power protection, lane transceiver mode, initial power-up done, TX disable override, TX MPLLA/MPLLB DCC range/full/half bank values, TX calibration done status/bank selection/code registers, RX startup/continuous algorithm skip controls, RX fast flags, RX VDAC/IDAC offsets, RX DFE offsets, RX IQ calibration parameters, and RX DCC/IQ calibration bank values through bank 2.

## Control Flow

There is no local program control flow. The closest visible control concepts are hardware/FSM controls encoded as bitfields:

- Request/acknowledge handshakes (`REQ`, `ACK`, `RESET`) for TX/RX PCS and PMA transfer interfaces.
- Override-enable pairs (`*_OVRD_EN`) that determine whether override values drive hardware signals.
- IRQ status, mask, enable, clear, and ACK fields for TX/RX lane events.
- FSM jump, command-start, override, breakpoint, status, fast-path, and skip-calibration bits.
- Calibration and adaptation sequence controls, especially `SKIP_*`, `FAST_*`, `CAL_DONE`, `ADAPT_*`, `MARGIN_*`, and DCC/IQ bank fields.

Any real sequencing is performed by driver code and hardware state machines outside this header. This chunk only provides field constants used by that code.

## State And Semantics

The macros expose hardware state grouped around one raw lane:

- Link and lane state: lane link number, lane transceiver mode, context selection, rate, width, pstate, low-power/data/invert controls, and clock readiness.
- PLL and power state: MPLLA/MPLLB state, select, enable, restore calibration, supervisor state, VREG bypass, VBOOST, IBOOST, and initial/firmware power-up done bits.
- Loopback and detection: RX-to-TX parallel loopback, TX-to-RX serial loopback, DETRX request/result, CDR detect, and signal-detect startup skip controls.
- Calibration/adaptation: DCC, IQ, DFE, AFE, CTLE, VGA, phase, reference-level, margining, recalibration skip/force controls, and calibration done bits.
- Debug and recovery: FSM scratch/status/breakpoint controls, SRAM recovery registers, CCA loop/wait counters, and firmware state flags.

Most fields are represented as low-width masks inside 16-bit words. Multi-bit fields include examples such as context selectors, rate/width, EQ settings, PPM drift, margin IQ/VDAC values, DCC range codes, banked full/half calibration values, and FSM jump/breakpoint addresses.

## Dependencies

This header depends only on the C preprocessor. Downstream users are expected to include it with the matching DCN 3.2 register offset header and common AMDGPU/DC register access helpers that combine register addresses, masks, and shifts for read-modify-write operations.

The macro names are generated and must remain synchronized with the corresponding ASIC register address definitions. This chunk does not define register addresses, accessors, or higher-level abstractions; it only defines field positions and masks.

## Risks

- Incorrect mask/shift pairing would silently corrupt hardware register programming. The visible chunk has a one-to-one count of shift and mask macros, which is consistent with generated field definitions.
- Reserved masks are numerous. Writers must avoid treating them as usable fields and should preserve reserved bits unless hardware documentation says otherwise.
- Override fields are often split into value and enable bits. Setting an override value without its enable bit, or leaving an enable bit asserted unexpectedly, can change PHY behavior or make hardware state diverge from firmware/FSM-owned state.
- IRQ clear registers use separate `*_CLR` fields. Callers must distinguish status bits from clear/ack bits; many names differ only by suffix.
- Calibration skip and fast-path bits can bypass PHY bring-up or adaptation work. Misuse can cause link-training, signal-integrity, or power-state failures.
- The file is generated and oversized. Manual edits are risky because naming, spacing, and adjacent lane/register patterns are likely consumed by scripts or register helper macros elsewhere.

## Unresolved Cross-Chunk References

- The chunk starts cleanly at `C20_PHY_CR3_RAWLANE3_DIG_TX_PCS_XF_LANE_OVRD_IN_0` line 175739, so no preceding partial register definition is visible at the start.
- The chunk ends at line 178196 with only the comment for `C20_PHY_CR3_RAWLANEAON0_DIG_RX_DCC_HALF_PHASE_BANK_2`. Its shift/mask definitions are outside this requested range and must be handled by the following chunk.
- The register address definitions, generated source metadata, include guards, and any users of these macros are outside this chunk.
- Repeated banked patterns imply related bank 3 RX DCC/IQ definitions likely continue after this chunk, but they are not visible here.
