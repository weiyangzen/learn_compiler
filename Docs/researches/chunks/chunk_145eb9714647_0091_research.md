# Chunk Research: chunk_145eb9714647_0091

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 219606-222083

## Scope

This chunk is a generated C preprocessor register-field surface for AMD DCN 3.2.0 C20 PHY CR4 lane digital register masks. It contains no executable functions, structs, enums, or runtime control flow. The API exported by the chunk is the set of `#define` constants naming bit shifts and bit masks for 16-bit register fields under two major register namespaces:

- `C20_PHY_CR4_RAWLANEX_DIG_*`, covering per-lane TX/RX interrupt, PCS/FW/PMA transfer, RX control, and firmware FSM controls.
- `C20_PHY_CR4_RAWLANEAONX_DIG_*`, covering always-on TX/RX firmware state, SRAM recovery, startup/continuous algorithm controls, fast flags, calibration banks, DCC/IQ values, offsets, and adaptation result banks.

Within the requested range there are 393 register comment markers and 2085 `#define` lines, split almost evenly between `__SHIFT` and `_MASK` constants. The macros are consumed as symbolic bitfield metadata by driver code that reads, writes, masks, or packs hardware register fields.

## API Surface

The visible API pattern is consistent:

- Register sections are introduced by comments such as `//C20_PHY_CR4_RAWLANEX_DIG_RX_IRQ_CTL_IRQ_MASK`.
- Each field has a `...__FIELD__SHIFT` macro defining the bit offset.
- Each field has a corresponding `...__FIELD_MASK` macro defining the already-shifted bit mask.
- Reserved bits are explicitly exposed as `RESERVED_*` shift/mask macros and should normally be preserved or ignored by writers.
- Masks use `L`-suffixed integer constants, usually 16-bit-wide masks such as `0x0001L`, `0x00FFL`, `0xFF00L`, or `0xFFFFL`.

Major visible register groups:

- TX interrupt/control path: `RAWLANEX_DIG_TX_IRQ_CTL_*`, `RAWLANEX_DIG_TX_CTL_*`, and `RAWLANEX_DIG_TX_PMA_XF_*` define TX IRQ enables, IRQ status/clear bits, rate/reset/request/loopback/rtune/termination/lane-mode interrupts, TX FSM control bits, clock selection, FW power-up done, MPLL restore calibration enables, and PMA transfer override/input/output bits.
- RX PCS/FW transfer path: `RAWLANEX_DIG_RX_PCS_XF_*` and `RAWLANEX_DIG_RX_FW_XF_*` define override/input/output fields for reset, request, pstate, low-power detect, rate, width, DFE bypass, margining, adaptation requests, ACK/FOM/TX pre-main-post direction, and RX clock gate/reset bits.
- RX IRQ/control path: `RAWLANEX_DIG_RX_IRQ_CTL_*` defines IRQ masks, enable flags, status bits, and clear bits for RX reset, request, rate, pstate, adapt request/disable, termination, and margining lifecycle events. `RAWLANEX_DIG_RX_CTL_*` defines RX termination code, off-channel/adaptation status, PPM drift, CDR detect state, PMA miscellaneous controls, adapt-mode controls, FOM/reference-error reports, IQ/phase adjustment, margin delta/status/error, RX FSM IRQ enables, and IQ code read/write fields.
- Firmware FSM path: `RAWLANEX_DIG_FSM_*` defines FSM override/jump/control, breakpoints, address/status monitor, FW config stage, scratch registers, CR lock, fast-mode flags, skip flags for many TX/RX startup/rate/continuous calibration and adaptation steps, and RX calibration status.
- Always-on TX path: `RAWLANEAONX_DIG_TX_*` defines TX firmware state bits, memory breakpoint, SRAM recovery control/address/iteration, CCA loop/wait counts, TX startup/continuous algorithm skip controls, fast flags, high-power protection override/input, lane transceiver mode override/input, initial power-up done, TX disable override, MPLLA/MPLLB DCC range/full/half calibration banks 0-3, per-bank calibration done bits, aggregate calibration done bits, selected DCC code outputs, calibration bank selection, and a TX input state bit.
- Always-on RX path: `RAWLANEAONX_DIG_RX_*` defines startup calibration skip controls, startup adaptation skip controls, continuous algorithm skip controls, fast flags, VGEN/sigdet/AFE/REF/DFE setup offsets, VDAC range selection, DCC/IQ calibration banks 0-3, per-bank and aggregate calibration done bits, DCC/IQ selected code outputs, IQ control limits, adaptation mode/result fields for ATT/VGA/CTLE/DFE taps, DFE tap1 offsets, offset-valid bits, IQ adaptation values, reference errors, and adaptation done bits.

## Control Flow

There is no local control flow in this chunk. Control flow is implicit in downstream driver use:

- IRQ-related status and clear macros describe a polling or interrupt-service flow where software reads one-bit status registers and writes corresponding one-bit clear registers.
- `_IRQ_MASK` and `_IRQ_EN_FLAGS` fields gate whether hardware events are masked, enabled, or allowed to block acknowledgements.
- Override fields usually pair a value bitfield with an `_OVRD_EN` bit; driver code must set both consistently when forcing hardware/firmware transfer signals.
- FSM skip/fast flags affect hardware firmware sequencing for startup, rate-change, power-up, calibration, and adaptation paths. They are declarative bit definitions here; the actual sequencing is outside this header.
- Calibration bank fields expose banked state for algorithms that choose bank 0-3 data, done bits, and aggregate selected code outputs.

## State

The macros describe hardware register state rather than C memory state. Visible state categories include:

- Interrupt state: mask, enable, status, and clear bits for TX and RX lane events.
- Transfer-interface state: PCS/FW/PMA override, input, output, ACK, request, reset, pstate, rate, width, lane mode, low-power detect, RX valid, and clock enable/reset fields.
- Calibration/adaptation state: DCC range/full/half values, IQ calibration bounds and selected values, calibration done flags, startup/continuous skip controls, FOM/reference-error measurements, PPM drift, CDR detect state, and adaptation done/result fields.
- Debug and firmware state: FW scratch registers, FSM status monitor, FW config stage, breakpoints, SRAM recovery registers, and CR lock state.
- Analog/DSP offset state: VDAC, IDAC, CTLE, VGA, AFE, DFE phase/data/bypass/error offsets, and DFE tap offset validity.

Because these are mask/shift definitions only, the chunk does not define storage duration, initialization, synchronization, or register access ordering. Those concerns belong to hardware accessors and call sites in other source files.

## Dependencies

Direct dependencies are minimal:

- The file must be included by C/C++ preprocessor-aware build units that understand `#define`.
- Consumers depend on exact macro names matching generated register-address headers and AMD driver register access helpers elsewhere in the tree.
- The values depend on the C20 PHY CR4 / DCN 3.2.0 hardware register layout; changing any bit position or mask would change the ABI between driver code and hardware.

Implicit dependencies visible from naming:

- `*_IRQ_*` macros depend on matching hardware semantics for status and write-to-clear registers.
- `*_OVRD_IN_*`, `*_IN_*`, `*_OVRD_OUT_*`, and `*_OUT_*` groups depend on paired producer/consumer hardware interfaces. A value field without its corresponding override-enable field may be inert.
- Banked calibration fields depend on consistent bank selection fields such as `TX_CAL_BANK_SEL` and `RX_CAL_BANK_SEL`.
- Reserved masks depend on hardware preserving undocumented bits; write paths should avoid clobbering reserved bits unless a generated register programming table explicitly requires it.

## Risks

- Off-by-one or stale generated constants would be high impact: these macros directly control hardware register bit packing.
- The header has no type safety. Callers can combine masks from unrelated registers or write unshifted values unless helper macros enforce packing discipline.
- Many fields are single-bit flags with similar names across TX/RX, `RAWLANEX`/`RAWLANEAONX`, and bank 0-3 variants; copy/paste mistakes are easy.
- Reserved-field macros make it possible for careless code to write reserved bits instead of preserving them.
- The chunk is generated and very repetitive; manual edits would be risky and hard to review.
- Interrupt clear fields are separate from status fields. Using a status mask against the wrong clear register, or assuming read/modify/write semantics for write-to-clear bits, can produce lost or stuck interrupts.
- Override value and override-enable fields are split. Setting only the value or leaving an override enabled after a transient operation can leave the PHY in a forced state.
- Banked calibration/adaptation fields require consistent bank selection and done-bit checks; reading a selected code without validating the relevant done flag may report stale calibration data.

## Unresolved Cross-Chunk References

- The range begins at line 219606 with `C20_PHY_CR4_RAWLANEX_DIG_TX_IRQ_CTL_IRQ_MASK__RESERVED_15_8_MASK`, the tail of a register whose preceding shift and mask definitions are outside this chunk. The full `TX_IRQ_CTL_IRQ_MASK` field set must be reconstructed from the previous chunk.
- The range ends at line 222083 in the middle of `C20_PHY_CR4_RAWLANEAONX_DIG_RX_DFE_DOL_TAP1_OFST_BANK_1`; only the comment and shift definitions are visible here. Its mask definitions continue in the next chunk.
- Address definitions for these register names are not in this slice. They are likely in a paired `*_offset.h` or related generated ASIC register header.
- Actual call sites that use these macros, including register access wrappers, interrupt handlers, PHY bring-up code, and calibration routines, are outside this chunk.
- Semantic meanings for numeric encodings such as lane mode, rate, pstate, adapt mode, CDR detect state, and DCC/IQ code units are not documented in this slice.
