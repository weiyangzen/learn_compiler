# Chunk Research: chunk_bb93c620c309_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 71794-74207

## Scope

This chunk is a generated-style register bitfield mask/shift slice for AMD DCN 4.1.0 display hardware. It contains only preprocessor definitions and register-name comments. There are no C functions, types, storage objects, or executable control-flow constructs in this range.

The visible macros map register fields to two exported constants per field:

- `...__<FIELD>__SHIFT`: bit offset within the register.
- `...__<FIELD>_MASK`: bit mask for extracting or composing that field.

## APIs And Exports

The public surface of this chunk is the set of `#define` constants consumed by AMDGPU/DCN register access helpers elsewhere in the driver. The chunk covers these hardware register groups:

- Tail of lane 3 ASIC TX override input register `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_1`, then lane 3 ASIC TX/RX override and ASIC-facing input/output registers through `TX_OVRD_IN_5` and `TX_OVRD_OUT_1`.
- Lane 3 TX power-control registers for P-states `P0`, `P0S`, `P1`, and `P2`, plus TX power-up timing and DCC DAC bank/control/address/ack fields.
- Lane 3 TX clock alignment, LBERT, RX status match/statistic/sample/counter/control registers.
- Lane 3 digital-to-analog TX override/status/equalization/DCC-DAC fields and lane 3 analog TX measurement, power, ATB, DCC, termination, mux, vreg, and reserved fields.
- RAW common (`DPCSSYS_CR0_RAWCMN`) control, MPLLA/MPLLB override, spread-spectrum control, MPLL state, calibration/status, OCLA, supervisor analog override, firmware/id-code, RTUNE, SRAM, power-gate, supply, vref, resistor, reference-range, and misc configuration fields.
- RAW lane 0 PCS/PMA/FSM/IRQ/TX/RX control fields, including PCS TX/RX override and PCS-facing state, ATE overrides, RX adaptation/equalization/phase calibration, FSM fast-state monitors, interrupt status/clear/mask registers, PMA lane/supply/TX/RX/MPHY fields, and TX/RX controller status.

All exports are simple compile-time constants. The chunk does not define register addresses; those are expected to live in the companion address header or another part of this same generated register family.

## Control Flow

There is no runtime control flow in this chunk. Logical hardware flows implied by the bitfields include:

- Override handshakes: many registers pair an override value bit or field with an `..._OVRD_EN` bit, implying callers must set both the desired value and the enable bit for the override to take effect.
- Request/acknowledge paths: TX/RX fields include `REQ`, `ACK`, `DETECT_RX_REQ`, `DETRX_RESULT`, `SHIFT_ACK`, DAC `ACK`, adaptation `ACK`, IRQ status, and IRQ clear fields.
- State-machine visibility: `DPCSSYS_CR0_RAWLANE0_DIG_FSM_*` exposes FSM override control, status monitor bits, fast-state shortcuts, calibration statuses, flags, lock state, DCC status, EQ update flags, and phase offset state.
- Power and clock sequencing: lane 3 TX P-state registers and RAW lane TX/RX control fields expose clock enable, reset, data enable, power-state, MPLL selection, MPLL state, and RX detection permissions.

The chunk itself does not enforce any ordering. Ordering requirements are implicit in the hardware programming sequences used by driver code outside this header.

## State And Data Model

The state represented here is hardware register state, not software-owned memory. Important state clusters visible in the range are:

- Lane 3 TX/RX datapath state: `PSTATE`, `RATE`, `WIDTH`, `MPLLB_SEL`, reset, disable, data enable, low-power detect, beacon, async data/enable, pre/main/post cursor, and detect-RX fields.
- Lane 3 analog TX state: reference generator, VCM hold, analog/word clocks, MPLLA/MPLLB clock enables, reset, serial enable, data rate, RX detect, equalization leg pull controls, pre/post EQ, termination, DCC calibration, VREG, ATB, and measurement controls.
- Lane 3 statistics and diagnostics: match masks/patterns, statistic sources, sample count, seven statistic counters, LBERT mode/pattern, OCLA selectors, and scope/status fields.
- RAW common shared PHY state: MPLLA/MPLLB dividers, bandwidth, SSC, fractional-N controls, calibration-disable overrides, RTUNE values for RX/TXDN/TXUP lanes 0-7, SRAM init status, power-gate/supply/resistor/reference override values, and ID codes.
- RAW lane 0 PHY/PCS state: TX/RX override values, PCS-facing TX/RX state, ATE and loopback controls, adaptation and equalization state, termination controls, PMA override/PMA-facing signals, FSM fast-state and interrupt state.

Reserved fields are explicitly defined as masks and shifts in many registers. Consumers should preserve reserved bits unless the hardware documentation says otherwise.

## Dependencies

This chunk depends on the surrounding AMDGPU register access infrastructure to be useful:

- C preprocessor inclusion of this header by DCN 4.1.0 register mapping code.
- Companion register-offset headers that provide base register addresses matching these `*_SHIFT` and `*_MASK` names.
- Driver helper macros/functions that combine masks and shifts for read-modify-write operations, such as the AMD display register programming helpers outside this file.
- Hardware documentation or generated register database consistency for field widths, reserved bits, override semantics, and valid enumerated values.

There are no local includes or direct references in this chunk because it is a macro-only generated header segment.

## Risks

- Boundary truncation risk: the chunk starts after the first field of `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_1` and ends before all masks for `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1`; any per-register analysis must merge adjacent chunks.
- Generated data correctness is critical. A single wrong mask or shift can corrupt unrelated hardware bits during read-modify-write operations.
- Field naming includes override-enable pairs with similar names. Using a value mask without setting its corresponding `..._OVRD_EN` bit may make writes ineffective; setting enable bits without valid values may force unintended PHY behavior.
- Several registers expose low-level PHY, MPLL, DCC, termination, RTUNE, and calibration controls. Misprogramming can affect link training, clocking, signal integrity, RX detection, or power sequencing.
- Reserved masks are present and sometimes cover most of a 16-bit register. Code that writes whole registers instead of masked fields risks changing reserved bits.
- Similar lane/register prefixes can be confused: this chunk transitions from `LANE3`-specific registers to `RAWCMN` common registers and then `RAWLANE0` registers. Callers must pair these masks with the correct register offsets.

## Unresolved Cross-Chunk References

- Lines before 71794 contain the start of `DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_1`, including `NYQUIST_DATA__SHIFT`; this chunk only includes the remaining shifts and masks for that register.
- The preceding chunk likely contains lane 2 analog RX fields and the beginning of lane 3 ASIC override input definitions, needed to describe the complete lane-to-lane progression.
- Lines after 74207 contain the remaining masks for `DPCSSYS_CR0_RAWLANE0_DIG_PCS_XF_ATE_TX_OVRD_IN_1`, including beacon, loopback, async-data, and reserved masks, plus subsequent RAW lane 0 ATE RX/MPLL loop registers.
- Companion address definitions are outside this line range, so this chunk cannot by itself map any mask/shift macro to an MMIO address.
- Higher-level driver call sites that use these constants are outside the chunk; sequencing rules and valid field values must be inferred from those consumers or hardware specs during merged-file research.
