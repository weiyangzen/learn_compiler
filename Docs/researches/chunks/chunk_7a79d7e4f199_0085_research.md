# Chunk Research: chunk_7a79d7e4f199_0085

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 204866-207334

## Scope

This chunk is a generated-style register field slice from the AMD DCN 3.2.0 shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, storage, or direct MMIO access.

The range covers 2,469 source lines with 2,097 `#define` lines: 1,045 `__SHIFT` constants and 1,052 `_MASK` constants. It starts inside the mask list for `C20_PHY_CR4_RAWLANE0_DIG_RX_FW_XF_OVRD_IN_1`, then covers the tail of CR4 RAWLANE0 RX firmware/IRQ/control/PMA/FSM definitions, a broad CR4 RAWLANE1 TX PCS/FW/IRQ/control/PMA block, RAWLANE1 RX PCS/FW/IRQ/control/PMA definitions, and most RAWLANE1 FSM fast/skip controls. It ends inside `C20_PHY_CR4_RAWLANE1_DIG_FSM_SKIP_RX_DCC_RANGE_STARTUP_CAL`, after only the first shift constant for that register.

## APIs And Macro Surface

The public API surface is the generated bitfield naming contract:

- `C20_PHY_CR4_RAWLANE<n>_<block>_<register>__<field>__SHIFT` gives the field low-bit position.
- `C20_PHY_CR4_RAWLANE<n>_<block>_<register>__<field>_MASK` gives the raw bit mask.
- `//C20_PHY_CR4_RAWLANE...` comments group fields by register but emit no C symbols.

Major RAWLANE0 groups visible in this chunk:

- RX firmware crossbar fields: override/input/output handshake and adaptation fields such as reset, request, pstate, LPD, rate, width, DFE bypass, adapt request, IQ delta, ACK, RX-valid override, adaptation FOM, TX pre/main/post direction hints, and RX clock enables.
- RX IRQ control fields: aggregate IRQ masks/enables plus individual status and clear registers for reset, request, rate, pstate, adaptation request/disable, term control, global margin, IQ/VDAC margin start, margin error clear, margin init, and margin finish.
- RX control fields: term code, off-candidate/adaptation status, adaptation mode/select/enable, PPM drift, CDR detect status, PMA miscellaneous control, adaptation FOM/reference error/IQ left-right/phase-adjust/margin status/error, FSM IRQ enables, rate IRQ ACK, IQ code read/write, and phase-adjust update enable.
- RX PMA and FSM fields: PMA output/input/override signals; FSM override/jump/control, breakpoints, address/status monitors, firmware stage/scratch registers, CR lock, fast mode controls, and many fast/skip calibration/adaptation toggles.

Major RAWLANE1 groups visible in this chunk:

- TX PCS/FW/IRQ/control/PMA fields: lane override/input fields, TX reset/request/pstate/rate/width/pre/main/post/termination controls, ACK outputs, context configuration, IRQ masks/enables/status/clear, TX FSM and clock controls, firmware power-up done, MPLL resistor calibration controls, PMA override/input/output, and lane rtune fields.
- RX PCS/FW fields: RX reset/request/pstate/LPD/rate/width/DFE/adaptation override and input fields; PCS context configuration for CDR, DFE, EQ, VCO, signal detect, adaptation, off-candidate behavior, and unique ID; RX FW ACK/FOM/direction/clock fields.
- RX IRQ/control/PMA/FSM fields: the same interrupt, adaptation, margining, PMA, and FSM categories as RAWLANE0, replicated for RAWLANE1 through the requested boundary.

There are 372 visible register comment blocks in the requested range. Many registers are represented as 16-bit layouts with active fields plus explicit `RESERVED_*` fields.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time substitution:

1. A translation unit includes this header along with matching DCN register offset definitions.
2. Register helper macros or hand-written code token-paste or reference a register field name.
3. The helper uses the `__SHIFT` and `_MASK` constants to encode writes or decode reads.
4. Hardware-visible behavior occurs in the downstream MMIO/register access path, not in this header.

Within the generated text, each complete register usually follows a fixed layout: register comment, shift constants in bit order, then matching mask constants. The chunk boundaries interrupt that pattern at both ends.

## State And Data Semantics

This chunk defines no mutable C state. It describes hardware state fields for C20 PHY CR4 raw lanes.

The represented hardware state includes:

- Firmware-to-lane crossbar handshake and override state for RX and TX, including reset/request signaling, ACK returns, rate/width/power-state values, low-power detect, and DFE bypass.
- Interrupt mask, enable, status, and clear state for TX and RX events. RX side includes adaptation and margining events; TX side includes reset/request/rate, loopback enable/disable, rtune, term-control, and lane transceiver mode events.
- RX adaptation, calibration, margining, IQ, and phase-adjust state, including FOM/reference-error reports and control bits that can enable or acknowledge lane FSM events.
- TX and RX PMA/PCS interface state, including loopback controls, lane link number, PCS/PMA invert and data enables, termination/rtune controls, context configuration, and unique IDs.
- FSM and firmware scratch state for lane bring-up, fast modes, breakpoints, status monitors, lock bits, firmware configuration stage, and skip controls for analog, DFE, IQ, DCC, VCO, phase, signal-detect, buffer, bypass, and margining calibration/adaptation steps.

Override registers commonly pair a value field with an `*_OVRD_EN` bit. The value alone may not affect hardware unless the matching enable bit is set; conversely, enabling an override with a stale value can force unexpected PHY behavior.

Reserved masks are part of the generated field contract. They mark unused or undocumented bits and help consumers preserve non-target bits in read-modify-write sequences.

## Dependencies

- Direct language dependency is only the C preprocessor.
- These constants are meaningful only with matching register offset/address definitions, expected in the same ASIC register family such as `dcn_3_2_0_offset.h`.
- In-tree includers of `dcn_3_2_0_sh_mask.h` include DCN 3.2 DMUB, IRQ service, GPIO factory/translation, clock manager, resource setup, and amdgpu GMC code. Those files provide the runtime register access paths outside this chunk.
- Register access depends on AMDGPU/DC display MMIO helpers and generated register-list macros that expect exact macro names and suffixes.
- The nearby `dpcs_4_2_3_sh_mask.h` file has corresponding-looking C20 PHY field families and may be useful for generated-header comparison, but it is a separate register contract.

## Risks And Invariants

- Exact generated values are the key invariant. A wrong shift or mask can redirect a write to adjacent control or reserved bits.
- Field names are effectively source-level ABI for generated register helpers. Renaming, deleting, or changing the double-underscore suffix pattern can break token-pasted users even if no direct textual reference is obvious.
- Lane/register prefixes must not be mixed casually. RAWLANE0 and RAWLANE1 layouts often mirror each other, but correctness still depends on pairing the field mask with the matching register address.
- IRQ status and IRQ clear registers have very similar names. Confusing `*_IRQ`, `*_IRQ_CLR`, aggregate mask, and enable-flag registers can compile while changing interrupt behavior.
- Calibration and power/FSM skip controls are hardware-sensitive. Setting skip or fast-mode fields can bypass normal PHY sequencing and may create link-training, CDR, VCO, DFE, DCC, margining, or signal-detect failures.
- Reserved fields cover many high bits and sometimes most of a register. Writes should preserve reserved bits unless hardware documentation explicitly allows otherwise.
- The chunk starts and ends mid-register, so standalone analysis cannot verify complete mask/shift pairing at those boundaries.

## Unresolved Cross-Chunk References

- Previous chunk: `C20_PHY_CR4_RAWLANE0_DIG_RX_FW_XF_OVRD_IN_1` begins before line 204866. This chunk contains only its trailing masks for LPD override, rate, width, DFE bypass, and reserved bit 15.
- Next chunk: `C20_PHY_CR4_RAWLANE1_DIG_FSM_SKIP_RX_DCC_RANGE_STARTUP_CAL` continues after line 207334 with the reserved shift and both masks. Later RAWLANE1 FSM skip controls also continue outside this range.
- Register offsets, base addresses, index calculations, and generated register lists are outside this header slice, so this chunk cannot resolve absolute MMIO addresses.
- Runtime sequencing for PHY reset, adaptation, calibration, margining, IRQ handling, and firmware handshakes is not present here and must be resolved from driver code and hardware documentation.
- The generator or ASIC register database that produced these constants is not visible in this range; semantic descriptions are inferred from generated names and neighboring register grouping.
