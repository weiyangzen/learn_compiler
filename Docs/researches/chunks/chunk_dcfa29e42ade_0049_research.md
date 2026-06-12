# Chunk Research: chunk_dcfa29e42ade_0049

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 118804-121368

## Scope

This chunk is generated-style C preprocessor metadata for the AMD NBIO 6.1 DWC E12MP PHY X4 namespace, specifically `DWC_E12MP_PHY_X4_NS_X4_3_*` register fields. It contains only macro definitions and register comment anchors: no C functions, structs, enums, storage, conditionals, loops, or inline helper logic.

The range starts mid-definition with the mask for `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMN_DIG_MEM_CMN5_B2_R20`; that register's `DATA__SHIFT` line is immediately before this chunk. It then covers the tail of common memory table `CMN5`, most of common memory table `CMN6`, common PLL/control override registers, all visible raw lane 0 PCS/FSM/AON/IRQ/PMA/TX/RX control field definitions, and the first part of raw lane 1 PCS/FSM/AON definitions. The chunk ends inside `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANE1_DIG_AON_FAST_FLAGS`, after the mask for `FAST_RX_DFE_ADAPT`; the remaining `FAST_FLAGS` masks are in the next chunk.

Visible generated scale:

- 593 register comment anchors in the requested range.
- 1,972 `#define` lines in the requested range.
- 357 visible `RESERVED_*` shift/mask definitions.
- Most field masks are 16-bit values with an `L` suffix, matching the PHY register width style used throughout this section.

## APIs And Data Defined

The public interface is a flat macro namespace for register bitfields. Consumers include this header and use constants of the forms:

- `DWC_E12MP_PHY_X4_NS_X4_3_<REGISTER>__<FIELD>__SHIFT`
- `DWC_E12MP_PHY_X4_NS_X4_3_<REGISTER>__<FIELD>_MASK`

No register addresses are defined here. The companion offset header for NBIO 6.1 is needed to map these field layouts to MMIO/register offsets.

The visible macro groups are:

- `RAWCMN_DIG_MEM_CMN5_B2_R20` through `RAWCMN_DIG_MEM_CMN5_B7_R31`, with the first register partial. These are common digital memory table entries, each exposing one full-width `DATA` field with mask `0xFFFFL`.
- `RAWCMN_DIG_MEM_CMN6_B0_R0` through `RAWCMN_DIG_MEM_CMN6_B6_R31`. These continue the same 16-bit memory table pattern and stop before `CMN6_B7`, which is outside the chunk.
- `RAWCMN_DIG_CMN_CTL`, exposing `PHY_FUNC_RST`.
- `RAWCMN_DIG_MPLLA_*` and `RAWCMN_DIG_MPLLB_*` override inputs for bandwidth and spread-spectrum control/enable. These define value fields, enable bits, SSC range, fractional-N control, SSC clock select, and override enable bits.
- `RAWLANE0_DIG_PCS_XF_*`, covering TX and RX PCS crossbar override, live PCS input, override output, PCS output, RX adaptation acknowledge/FOM, directed TX pre/main/post controls, and lane number.
- `RAWLANE0_DIG_FSM_*`, covering FSM command override, current memory address monitor, status monitor, individual fast-mode flags for RX/TX calibration and power-up stages, and common calibration status.
- `RAWLANE0_DIG_AON_*`, covering always-on analog/DFE calibration offsets, phase adjustment, data/bypass/error VDAC offsets, IQ phase adjustment, MPLL coarse tune, RTUNE values, power-up/adaptation completion, fast flags, DFE tap adaptation values, slicer control, lane common calibration status, and adaptation control registers `ADPT_CTL_0..7`.
- `RAWLANE0_DIG_IRQ_CTL_*`, covering reset-return request, RX reset/request/rate/pstate/adaptation IRQ status registers, matching clear registers, and an aggregate IRQ mask register.
- `RAWLANE0_DIG_PMA_XF_*`, covering lane/supervisor override inputs/outputs, TX/RX request/reset override outputs, PMA acknowledge inputs, and lane RTUNE request.
- `RAWLANE0_DIG_TX_CTL_*` and `RAWLANE0_DIG_RX_CTL_*`, covering TX wait timing, RXDET permission per P-state, TX clock enable/selection, RX FSM enable/rate-change behavior, LOS masking delay, RX data enable override timing, and continuous offcan/adaptation status.
- `RAWLANE1_DIG_PCS_XF_*`, a second-lane repeat of the same PCS TX/RX interface and adaptation macros visible for lane 0.
- `RAWLANE1_DIG_FSM_*`, a second-lane repeat of FSM override, status, fast-mode single-bit registers, and common calibration status.
- `RAWLANE1_DIG_AON_*`, beginning the second-lane always-on calibration/adaptation block through the early masks of `FAST_FLAGS`.

## Control Flow

There is no executable control flow in this chunk. The generated declaration order is the only sequence:

1. A `//DWC_E12MP_PHY_X4_NS_X4_3_*` comment names a register.
2. One or more `__SHIFT` macros define bit positions.
3. Matching `_MASK` macros define bit masks.
4. The next register comment starts the next group.

The implied runtime flow is external to this file: driver code reads or writes a PHY register using an address macro from a companion header, then uses these masks and shifts to extract, test, compose, or update individual fields. The override registers imply a common hardware-control pattern: software writes a value field and an accompanying enable bit such as `OVRD_EN`, `*_OVRD_EN`, `LANE_OVRD_EN`, `SUP_STATE_OVRD_EN`, or `*_CTL_OVRD_EN` to take control from firmware/hardware state machines. This header does not implement that sequencing or enforce safe ordering.

The lane FSM groups imply another external flow: software may monitor `STATE`, `CMD_RDY`, ALU flags, wait counters, and mask-disabled bits, and may request a jump/start through `FSM_JMP_ADDR`, `FSM_JMP_EN`, `FSM_CMD_START`, and `FSM_OVRD_EN`. The chunk only names those fields.

IRQ groups imply a status/clear/mask flow for RX-related events. The field naming separates status registers such as `RX_RESET_IRQ`, clear registers such as `RX_RESET_IRQ_CLR`, and the aggregate `IRQ_MASK`; the actual interrupt handling policy is outside this range.

## State Semantics

The macros describe hardware-visible PHY state, not software-owned data structures.

- Common memory table registers (`RAWCMN_DIG_MEM_CMN5/CMN6`) expose opaque 16-bit `DATA` entries. Their meaning likely depends on the PHY microcode/register database, not on this header.
- `PHY_FUNC_RST` is a common reset bit for the PHY functional logic. Its reserved upper bits must be treated according to the hardware access contract.
- MPLLA/MPLLB bandwidth and SSC override fields can force PLL bandwidth, spread-spectrum range, fractional-N control, SSC clock select, and SSC enable behavior. The visible value-plus-enable pattern indicates software can override normal PLL control when the enable bit is asserted.
- PCS TX/RX fields model lane link-control state: reset, request, detect-RX request/result, acknowledge, P-state, low-power detect, width, rate, MPLL selection/enable, master MPLL state, VBoost, IBoost, RX VCO load/low-frequency values, LOS threshold, reference load, adaptation request/continue, and offcan continue.
- FSM fields model internal microcontroller/state-machine control and observation: jump address, command start, override enable, memory address monitor, state, command-ready, ALU overflow/result, wait-count status, and read/write mask-disabled status.
- Fast-mode fields represent shortcut or cached calibration behavior for RX startup, RX adaptation, AFE/DFE/bypass/reference-level/IQ calibration, supervisor handling, TX common mode, TX RX detect, RX power-up, RX VCO wait, and RX VCO calibration.
- AON calibration fields hold analog and DFE trim/adaptation state: AFE ATT/CTLE/VGA IDAC offsets, summer/phase/data/bypass/error VDAC/IDAC offsets for even/odd paths, phase adjustment maps, IQ phase adjustment, MPLL coarse tune values, RTUNE RX/TX values, adaptation outputs for ATT/VGA/CTLE/DFE taps, slicer control, common-calibration status, and adaptation control knobs.
- PMA crossbar fields model PMA-side lane and supervisor control: MPLLA/MPLLB enables/states, RTUNE acknowledge/request, TX/RX request/reset override values, override enables, and PMA ACK inputs.
- TX/RX control fields expose timing and policy knobs: MPLL-off wait time, whether RXDET is allowed in P0/P0S/P1/P2, TX clock enable/selection, RX control FSM enable, rate-change-in-P1 behavior, LOS mask counts, data enable override counts, internal reference tracking counts, and continuous adaptation/offcan enable status.

## Dependencies

- The matching NBIO 6.1 offset header supplies register addresses. This chunk provides only field layout.
- The matching default/reset header, if present for this generated register family, is needed for reset values. No reset/default values are visible here.
- Runtime consumers are expected to be AMDGPU/NBIO/PHY register access code that combines these macros with generated register offsets and low-level MMIO or indirect register helpers.
- Correct interpretation depends on the Synopsys DWC E12MP PHY register specification or AMD generated register database for access permissions, legal encodings, reset behavior, sticky bits, write-one-to-clear bits, self-clearing bits, and side effects.
- The `L` suffix makes masks long integer constants. That is normal in these AMD generated headers, but consumers should still cast or use helper macros consistently when composing wider register values.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask still compiles but can read or modify the wrong hardware bit.
- Shift/mask pairs must stay synchronized. For example, fields shifted by `0xb`, `0xc`, `0xd`, or `0xf` must have masks covering the same bit positions.
- Many registers use value-plus-enable override pairs. Setting a value without its enable may do nothing; setting an enable with an unintended value can force PHY state away from normal hardware or firmware control.
- Reset, request, rate, width, P-state, MPLL, VCO, RX adaptation, and calibration fields can affect link bring-up and training. Bulk writes or stale cached values are risky unless the caller preserves unrelated and reserved bits.
- The common memory table entries are opaque full-width `DATA` registers. Without the corresponding table semantics, consumers cannot infer whether a write changes firmware data, calibration tables, or hardware sequencer behavior.
- IRQ status, clear, and mask registers have similar names. Confusing a clear macro with a status macro, or masking the wrong bit, can lose or hide RX events.
- Repeated lane 0 and lane 1 layouts should remain structurally consistent. Generator drift in one lane would not be caught by type checking because each macro name is distinct.
- Reserved masks cover large portions of many registers. The header names reserved bit ranges but does not specify whether writes must preserve reset values, write zero, or avoid touching them.
- The range has incomplete edge definitions, so it is not a standalone complete inventory for `RAWCMN_DIG_MEM_CMN5_B2_R20` or `RAWLANE1_DIG_AON_FAST_FLAGS`.

## Unresolved Cross-Chunk References

- `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMN_DIG_MEM_CMN5_B2_R20__DATA__SHIFT` is immediately before this range; only its `DATA_MASK` is visible here.
- Earlier `CMN5` memory entries before `B2_R20` are outside this chunk, so the merged report must recover the full start of `CMN5`.
- Later `CMN6` entries after `B6_R31`, including any `CMN6_B7` entries, are outside this chunk.
- The masks for `RAWLANE1_DIG_AON_FAST_FLAGS__FAST_SUP`, `FAST_TX_CMN_MODE`, `FAST_TX_RXDET`, `FAST_RX_PWRUP`, `FAST_RX_VCO_WAIT`, `FAST_RX_VCO_CAL`, and `RESERVED_15_15` appear after line 121368 and are therefore unresolved here.
- The continuation of lane 1 AON fields after `FAST_FLAGS`, plus lane 1 IRQ/PMA/TX/RX control fields if present, are outside this chunk.
- Register offsets, default values, include guards, file-level generation metadata, legal field encodings, and driver call sites are outside this requested line range.
