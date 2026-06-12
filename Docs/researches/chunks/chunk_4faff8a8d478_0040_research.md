# Chunk Research: chunk_4faff8a8d478_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 96342-98926

## Scope and Role

This chunk is a generated-style AMD NBIO 6.1 register bitfield header segment for Synopsys/DWC `E12MP_PHY_X4_NS_X4_2` PHY registers. It contains only C preprocessor constants: `__SHIFT` bit positions and matching `_MASK` values for 16-bit hardware register fields.

The visible range starts inside the `RAWCMN_DIG_MEM_CMN5_B0_R26` definition, covers the tail of common memory-bank `CMN5`, most of common memory-bank `CMN6`, common PHY reset and MPLL override controls, all visible lane 0 digital PCS/FSM/AON/IRQ/PMA/TX/RX control groups, and the beginning of the equivalent lane 1 PCS/FSM/AON groups. It ends mid-register at `RAWLANE1_DIG_AON_DFE_PHASE_EVEN_VDAC_OFST`, before that register's masks and before the remaining lane 1 AON/PMA/control groups.

This file does not implement executable logic. Its role is to provide stable symbolic masks and shifts used by AMDGPU NBIO/PCIe/PHY code when composing or decoding register values for this PHY block.

## Visible API Surface

- The chunk exposes 1,960 macro definitions under the naming convention `DWC_E12MP_PHY_X4_NS_X4_2_<REGISTER>__<FIELD>__SHIFT` and `DWC_E12MP_PHY_X4_NS_X4_2_<REGISTER>__<FIELD>_MASK`.
- `RAWCMN_DIG_MEM_CMN5_B0_R26` through `RAWCMN_DIG_MEM_CMN5_B7_R31` define common-memory data slots. Each visible register has a single full-register 16-bit `DATA` field with shift `0x0` and mask `0xFFFFL`; the chunk begins after the comment for `B0_R26`, so the comment anchor for the first visible register is in the previous lines.
- `RAWCMN_DIG_MEM_CMN6_B0_R0` through `RAWCMN_DIG_MEM_CMN6_B6_R31` define the same single-field `DATA` view for common-memory bank `CMN6`. The `CMN6_B7_*` continuation is not visible in this chunk.
- `RAWCMN_DIG_CMN_CTL` exposes `PHY_FUNC_RST`, a common PHY functional-reset bit.
- `RAWCMN_DIG_MPLLA_*` and `RAWCMN_DIG_MPLLB_*` expose PLL override inputs:
  - bandwidth override value and enable fields,
  - spread-spectrum range, fractional-N control, SSC clock select, and SSC control override enable,
  - SSC enable override value and override enable.
- `RAWLANE0_DIG_PCS_XF_TX_*` exposes lane 0 TX PCS and override controls: power state, low-power detect, data width, rate, MPLL selection/enables, master MPLL states, reset/request override values, detect-RX request, voltage/current boost override fields, ACK/result/status outputs, and TX request/state inputs.
- `RAWLANE0_DIG_PCS_XF_RX_*` exposes lane 0 RX PCS and override controls: rate, width, power state, low-power detect, reset/request override values, VCO/reference load overrides, LOS threshold override, adaptation request/continuous controls, CDR low-frequency state, AFE/DFE adaptation enables, RX equalizer settings, ACK/status outputs, adaptation ACK/FOM, TX pre/main/post direction feedback, and lane number.
- `RAWLANE0_DIG_FSM_*` defines lane 0 firmware/state-machine controls and monitors: FSM jump address and enable, command start, override enable, memory address monitor, status bits (`STATE`, `CMD_RDY`, ALU and wait flags, read/write-mask disabled flags), fast calibration/adaptation bypass bits, fast TX/RX power-up and VCO steps, and common-calibration status.
- `RAWLANE0_DIG_AON_*` defines lane 0 always-on analog/DFE observable or trim fields: AFE IDAC offsets, DFE summer/phase/data/bypass/error VDAC offsets for even/odd paths, RX phase-adjust linear/map controls, MPLL coarse tuning, RX/TX resistor tuning values, initial power-up done, RX adaptation ATT/VGA/CTLE/DFE tap values, adaptation-done flags, fast flag status, slicer controls, lane common-calibration status, and eight `ADPT_CTL_*` full 16-bit control registers.
- `RAWLANE0_DIG_IRQ_CTL_*` defines lane 0 interrupt request/status/clear/mask groups for reset-return request, RX reset/request/rate/pstate/adaptation request/adaptation disable events, corresponding clear bits, and an IRQ mask register with per-event mask fields.
- `RAWLANE0_DIG_PMA_XF_*` exposes lane 0 PMA transfer/override controls for lane power state, lane reset/request, supervisor power state and rates, TX/RX request and analog fields, return/status ACKs, PMA-side RX/TX state, and lane retune control.
- `RAWLANE0_DIG_TX_CTL_*` and `RAWLANE0_DIG_RX_CTL_*` expose lane 0 TX/RX finite-state-machine and clock controls, including override enables, TX/RX enable masks, clock ready flags, LOS mask control, RX data-enable override, and off-cancellation/adaptation continuous status bits.
- `RAWLANE1_DIG_PCS_XF_TX_*`, `RAWLANE1_DIG_PCS_XF_RX_*`, and `RAWLANE1_DIG_FSM_*` repeat the same PCS and FSM surface for lane 1 as lane 0, through `RAWLANE1_DIG_FSM_CMNCAL_STATUS`.
- The lane 1 AON section begins with AFE/DFE offset registers: `AFE_ATT_IDAC_OFST`, `AFE_CTLE_IDAC_OFST`, `AFE_VGA1_IDAC_OFST`, `DFE_SUMMER_EVEN_IDAC_OFST`, `DFE_SUMMER_ODD_IDAC_OFST`, and the first two shift definitions of `DFE_PHASE_EVEN_VDAC_OFST`.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header and use the macros as compile-time constants in register access expressions.

The implied hardware-control sequence is visible through register naming:

1. Common PHY code can manipulate `PHY_FUNC_RST` and MPLLA/MPLLB override controls.
2. Lane bring-up or debug code can program PCS/PMA TX and RX override inputs, then observe ACK, detect-RX, request, rate, state, and adaptation status outputs.
3. Calibration or diagnostic code can use the FSM override/jump/command registers and read back FSM status and memory address monitors.
4. Always-on lane code can read or override analog adaptation values, IDAC/VDAC offsets, DFE tap values, slicer state, retune values, and adaptation-complete/fast-path flags.
5. Interrupt handling can read lane IRQ event bits, write corresponding clear bits, and apply per-event masks.

The macros themselves do not enforce sequencing, locking, polling, or write-one-to-clear behavior; those rules must be supplied by the consuming driver code and the hardware programming guide.

## State Model

- All state represented here is hardware register state, not C storage. The macros describe bit positions inside 16-bit PHY register words, even though they are expressed as C integer constants with an `L` suffix.
- Most common-memory registers are opaque 16-bit `DATA` words. Their semantic layout is not decoded in this chunk; the address/register name carries the bank/row identity.
- Common control state includes a functional reset bit and PLL override state for MPLLA and MPLLB. Override registers consistently pair value fields with enable bits.
- Lane state is split across PCS transfer registers, FSM registers, AON analog/adaptation registers, IRQ registers, PMA transfer registers, and TX/RX control registers.
- Lane 0 is complete within this chunk from its PCS TX start through RX adaptation-continuous status. Lane 1 starts the same pattern but is only visible through the early AON offset registers.
- The field layout is mostly 16-bit and contiguous. Examples include full-width `DATA`, `MEM_ADDR`, and `ADPT_CTL_*` fields; low-bit status or enable fields; and reserved high-bit masks such as `RESERVED_15_1`, `RESERVED_15_8`, or `RESERVED_15_13`.
- Reserved fields are explicitly exposed as masks and shifts. Consumers should preserve reserved bits unless hardware documentation states that writing them is safe.

## Dependencies and Integration Points

- This header depends on companion NBIO 6.1 register offset/address headers for actual register addresses. This chunk supplies bit shifts and masks only.
- Driver call sites likely combine these constants with AMDGPU register helpers for field packing, field extraction, read-modify-write updates, and indirect PHY register access.
- The common-memory `CMN5` and `CMN6` entries likely integrate with generated or table-driven PHY firmware/microcode access paths. Their meaning cannot be inferred from the single `DATA` field in this chunk.
- PLL override fields integrate with link-rate programming, spread-spectrum clocking, and PHY bring-up or debug paths.
- PCS/PMA TX/RX fields integrate with lane power-state changes, rate/width negotiation, reset/request handshakes, detect-RX, CDR/VCO/reference-load programming, and equalization/adaptation.
- FSM override and monitor fields integrate with calibration/diagnostic routines that need to inspect or force the PHY internal state machine.
- AON fields integrate with analog front-end calibration and RX equalization/adaptation code, including CTLE, VGA, DFE taps, slicers, phase/data offsets, resistor tuning, and fast-calibration flags.
- IRQ status/clear/mask fields integrate with lane-level interrupt handlers. The status and clear registers are separate named groups in this chunk, so consumers must not confuse event observation with event acknowledgement.

## Risks and Invariants

- Because this file encodes hardware bit positions, a one-bit mask or shift error can silently program the wrong PHY field. The risk is amplified by repeated lane groups and near-identical MPLLA/MPLLB and lane0/lane1 definitions.
- The line range begins in the middle of `RAWCMN_DIG_MEM_CMN5_B0_R26`: its register comment appears just before the requested range. Any merged report should treat the first two visible macros as the tail of that prior register group.
- The line range ends in the middle of `RAWLANE1_DIG_AON_DFE_PHASE_EVEN_VDAC_OFST`: only shift definitions are visible here; the matching masks are in the following chunk.
- Common-memory `DATA` fields are opaque. A compiler or parser should not infer higher-level semantics from the uniform `0xFFFFL` mask.
- Override value/enable pairs must be handled atomically enough for the hardware protocol. Setting an enable with stale value bits, or changing value bits while override is active, could perturb a live PHY lane.
- Reset, request, ACK, clear, and mask fields likely have side effects beyond plain storage. Generic read-modify-write helpers must respect hardware semantics such as write-one-to-clear, latched status, or handshake-driven updates.
- Reserved masks are present and should remain named as generated. Tooling must preserve names such as `RESERVED_15_13_MASK` and must not drop reserved-field definitions if consumers rely on them for full-register masking.
- All masks in this chunk are 16-bit-wide or narrower despite using long constants. Consumers should treat values as unsigned hardware fields and avoid sign-extension assumptions.
- Lane 0 and lane 1 groups share many field names but are distinct hardware instances. Automated transformations must preserve the `RAWLANE0` versus `RAWLANE1` prefix exactly.

## Unresolved Cross-Chunk References

- Lines before 96342 contain the comment anchor and preceding fields for `RAWCMN_DIG_MEM_CMN5_B0_R26`, plus earlier `CMN5_B0` rows.
- The continuation of `RAWCMN_DIG_MEM_CMN6` after `B6_R31`, if any, is outside this chunk.
- The code that consumes these macros for NBIO/PCIe PHY programming, lane bring-up, calibration, interrupt handling, and diagnostics is outside this chunk.
- The actual register offsets and access mechanism for `DWC_E12MP_PHY_X4_NS_X4_2_*` registers are not visible here and must be resolved from companion `nbio_6_1` offset/header files.
- The lane 1 AON section continues after line 98926, starting with the masks for `RAWLANE1_DIG_AON_DFE_PHASE_EVEN_VDAC_OFST` and likely the remaining lane 1 AON, IRQ, PMA, TX, and RX control groups.
