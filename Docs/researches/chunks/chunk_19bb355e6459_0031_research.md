# Chunk Research: chunk_19bb355e6459_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 73880-76483

## Scope

This chunk is a generated-style AMD NBIO 6.1 register field mask header slice for a Synopsys `DWC_E12MP_PHY_X4_NS_X4_1` PHY instance. It contains only comment labels and C preprocessor `#define` constants for register field shifts and masks. There are no functions, structs, variables, conditionals, or executable statements in this range.

The range starts exactly at `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMN_DIG_MEM_CMN4_B7_R0` and ends exactly at `DWC_E12MP_PHY_X4_NS_X4_1_RAWLANE1_DIG_PCS_XF_RX_TXPRE_DIR`. It covers 1,948 macro definitions: 974 `__SHIFT` values and 974 matching `_MASK` values.

## APIs And Data Defined

The "API" exposed by this chunk is a set of preprocessor symbols consumed by AMD register access code. Each field normally has a pair:

- `...__FIELD__SHIFT`, the bit offset of the field inside the register.
- `...__FIELD_MASK`, the corresponding field mask, written as an `L`-suffixed hexadecimal literal.

The main register families visible here are:

- Raw common digital memory windows: `RAWCMN_DIG_MEM_CMN4_B7_R0` through `R31`, `RAWCMN_DIG_MEM_CMN5_B0` through `B7_R31`, and `RAWCMN_DIG_MEM_CMN6_B0` through `B6_R31`. Each register exposes a full 16-bit `DATA` field with shift `0x0` and mask `0xFFFFL`.
- Common digital control and MPLL override registers: `RAWCMN_DIG_CMN_CTL`, `MPLLA_*_OVRD_IN`, and `MPLLB_*_OVRD_IN`. These define PHY functional reset, MPLL bandwidth override value/enable fields, SSC range, fractional-N control, SSC clock select, and SSC enable override bits.
- Lane 0 PCS transfer registers: `RAWLANE0_DIG_PCS_XF_TX_*` and `RAWLANE0_DIG_PCS_XF_RX_*`. These include TX/RX override inputs, PCS inputs, override outputs, PCS acknowledgements, RX adaptation acknowledgement/FOM, TX pre/main/post direction feedback, and lane number.
- Lane 0 FSM and always-on status/configuration registers: `RAWLANE0_DIG_FSM_*` and `RAWLANE0_DIG_AON_*`. These define FSM override and status bits, fast calibration flags, analog front-end and DFE offset fields, RX phase/IQ/RTUNE values, adaptation results, adaptation control words, and lane common-calibration status.
- Lane 0 interrupt, PMA, TX control, and RX control registers: `RAWLANE0_DIG_IRQ_CTL_*`, `RAWLANE0_DIG_PMA_XF_*`, `RAWLANE0_DIG_TX_CTL_*`, and `RAWLANE0_DIG_RX_CTL_*`. These define IRQ status/clear/mask bits, PMA lane and supervisor override handshakes, PMA TX/RX request/reset override bits, lane retune request, TX FSM/clock controls, RX FSM controls, LOS mask count, RX data-enable override counts, and continuous adaptation/off-cancellation status bits.
- Beginning of lane 1 PCS transfer registers: `RAWLANE1_DIG_PCS_XF_TX_*` and `RAWLANE1_DIG_PCS_XF_RX_*` through `RX_TXPRE_DIR`. These mirror the lane 0 PCS TX/RX control and status layout for the visible subset.

## Control Flow

There is no runtime control flow in this chunk. The only operations are compile-time macro substitutions.

The implied control flow is external: driver code includes this header, reads or writes MMIO/indirect PHY registers named in a companion address header, then uses these `_MASK` and `__SHIFT` constants to compose fields, extract fields, or poll hardware status. For example, external code may enable an override bit, program a matching override value, then poll an `ACK`, `DONE`, or status bit described by one of these masks.

## State And Data Effects

This chunk mutates no software state by itself. The constants describe mutable hardware state in the NBIO PHY:

- Common PHY state: functional reset, MPLLA/MPLLB bandwidth overrides, spread-spectrum control, fractional-N control, SSC clock selection, and SSC enable override.
- Common memory-backed register state: the large `RAWCMN_DIG_MEM_*` region exposes full-width 16-bit data words, likely firmware, microcode, tuning, or sequencer memory/register windows whose semantic meaning is not visible in this mask-only header slice.
- Lane PCS state: TX/RX reset and request signaling, P-state, low-power detect, width, rate, MPLL selection/enable, master MPLL state, detect-RX request/result, override enable, vboost/iboost, RX adaptation controls, VCO/reference load values, CDR low-frequency state, equalization inputs, and handshake acknowledgements.
- Lane FSM state: FSM jump address, command start, override enable, monitored memory address, current state, command-ready flag, ALU flags, wait-count status, read/write mask disable state, fast-path calibration indicators, and common-calibration init/done flags.
- Lane AON analog/adaptation state: AFE/DFE offsets, RX phase adjustment, IQ phase adjustment, MPLL coarse tune values, RTUNE values, RX adaptation output values for ATT/VGA/CTLE/DFE taps, slicer controls, and packed fast flags.
- Lane interrupt/PMA/control state: RX reset/request/rate/P-state/adaptation IRQ bits and clear bits, IRQ masks, PMA lane/supervisor override inputs and outputs, PMA request/reset override outputs, retune request, TX clock/FSM controls, and RX LOS/data-enable/continuous-status controls.

All visible masks fit 16-bit register fields, with reserved masks covering unused high bits such as `0xFFFEL`, `0xF000L`, `0xFC00L`, or `0x8000L`.

## Dependencies

This chunk depends on surrounding generated AMD ASIC register headers for complete use:

- The companion NBIO 6.1 offset/address header provides register addresses or indices. This `_sh_mask` header only defines field positions and masks.
- AMD GPU register helpers provide the macros or inline functions that combine address constants with these shift/mask symbols for MMIO or indirect register access.
- The field names and layouts are generated from the NBIO 6.1 hardware register database for the `DWC_E12MP_PHY_X4_NS_X4_1` PHY block.
- Runtime meaning depends on hardware-level PCIe/PHY concepts: PCS, PMA, MPLLA/MPLLB, spread-spectrum clocking, RX adaptation, equalization, DFE/AFE calibration, RTUNE, lane FSM sequencing, and interrupt clear/mask semantics.

No local includes, conditional compilation, helper macros, or type definitions appear in the requested range.

## Risks And Invariants

- The chunk is generated register data. Manual changes to field names, shifts, masks, or suffixes would compile but could silently program or decode the wrong hardware bits.
- Shift/mask pairs must remain aligned. Many fields share common names across lane 0 and lane 1, so endpoint/lane prefix mistakes are especially easy to miss in review.
- Reserved masks are present as first-class definitions. Driver code should avoid treating reserved fields as writable configuration unless the hardware specification explicitly requires preserving or setting them.
- The repeated `RAWCMN_DIG_MEM_*` registers all expose a full `DATA` field. Their individual semantic meaning is not recoverable from this chunk; consumers need the register database or higher-level code to know which memory word is safe to write.
- Override registers usually pair a value bitfield with an enable bitfield. Programming the value without the matching enable, or leaving an enable asserted after a sequence, can change PHY behavior outside this header's visibility.
- Handshake/status fields such as `ACK`, `CMD_RDY`, `*_DONE`, IRQ clear bits, and adaptation flags imply ordering, polling, and clear semantics that are not documented here. The masks alone do not describe whether bits are sticky, write-one-to-clear, read-only, or self-clearing.
- All constants are `L`-suffixed literals. They are intended as register bit patterns; consumers should apply them to unsigned register values rather than signed arithmetic paths.
- The line range cuts through a repeated lane schema. Symmetry with lane 0 is visible for lane 1 PCS fields through `RX_TXPRE_DIR`, but later lane 1 fields are outside this chunk.

## Unresolved Cross-Chunk References

- Lines before this chunk contain earlier common memory blocks, ending with `RAWCMN_DIG_MEM_CMN4_B6_R31`; this chunk starts at `CMN4_B7_R0`.
- Lines after this chunk continue lane 1 PCS and likely lane 1 FSM/AON/IRQ/PMA/TX/RX control definitions. The visible range ends after `RAWLANE1_DIG_PCS_XF_RX_TXPRE_DIR`, so `RX_TXMAIN_DIR`, `RX_TXPOST_DIR`, `LANE_NUMBER`, and later lane 1 control/status blocks are not visible here.
- Companion register address definitions for these masks are outside this file range.
- Runtime accessor code, sequencing rules, locking, polling timeouts, and hardware side effects are in driver source files outside this chunk.
- The source register database that generated this file is not present in this chunk, so field reset values, access modes, and reserved-bit write requirements remain unresolved.
