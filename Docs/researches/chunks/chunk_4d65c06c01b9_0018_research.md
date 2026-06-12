# Chunk Research: chunk_4d65c06c01b9_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 41455-43872

## Scope

This chunk is a generated AMD DPCS 3.1.4 register shift/mask header segment. It contains only C preprocessor definitions and register-name comments. There are no functions, structs, variables, executable statements, loops, or branches.

The range starts inside `DPCSSYS_CR2_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL`, after most visible `__SHIFT` definitions for that register have already appeared in the previous chunk. It then covers the end of RAWLANE0 digital TX/RX/PCS override fields, a complete large run for RAWLANE1, a complete large run for RAWLANE2 through `PCS_XF_TX_OVRD_IN_2`, and the beginning of RAWLANE3 PCS TX override fields. The chunk ends inside `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN_1`, before the remaining mask definitions for that register.

Within the requested line range there are 2,147 `#define` lines and 271 visible register comment blocks. The register namespace is consistently rooted at `DPCSSYS_CR2_RAWLANE*`, indicating DPCS system, clock-recovery group 2, raw-lane digital/PCS/PMA/FSM/IRQ controls.

## API Surface

The exported API is a set of macro constants used by AMDGPU register access helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros define bit positions and bit masks for 16-bit-looking hardware register fields. Most masks fit inside `0xFFFFL`; fields are packed into low, middle, and high bit ranges and many blocks reserve unused upper bits through `RESERVED_*` masks.

Visible RAWLANE0 coverage is the tail of TX control plus RX control and PCS ATE override/output blocks:

- TX control: `TX_FSM_CTL`, `TX_CLK_CTL`, `TX_DCC_CONT_STATUS`, `OCLA`, and `UPCS_OCLA`.
- RX control: `RX_FSM_CTL`, `RX_LOS_MASK_CTL`, `RX_DATA_EN_OVRD_CTL`, `OFFCAN_CONT_STATUS`, `ADAPT_CONT_STATUS`, and `UPCS_OCLA`.
- PCS external interface and ATE override blocks: RX/TX override inputs, master MPLL loop enables, RX VCO/ref load override inputs, RX valid override output, and TX serial-loopback/data/async-data overrides.

RAWLANE1 and RAWLANE2 are the substantive complete lane patterns in this chunk. For each lane, the chunk exposes PCS, FSM, IRQ, PMA, TX control, RX control, and ATE override groups:

- PCS TX/RX interface macros cover TX override inputs, TX PCS inputs/outputs, RX override inputs, RX PCS inputs/outputs, RX adaptation acknowledge/FOM, RX TXPRE/TXMAIN/TXPOST direction controls, lane numbering, reserved slots, ATE override inputs, RX equalization override inputs, RX phase-2 calibration, TX/RX termination controls, and extra RX/TX override outputs.
- FSM macros cover override control, memory-address monitor, status monitor, fast RX startup/adaptation/calibration state bits, fast TX common-mode/RX-detect state bits, common calibration MPLL/RCAL status, continuous calibration/adaptation bits, flags, CR lock, TX DCC flags/status, OCLA observation controls, TX EQ update flag, and RX IQ phase offset.
- IRQ macros cover individual interrupt status and clear registers for RX reset/request/rate/pstate/adaptation/phase-2-calibration events, lane transceiver-mode and loopback events, DCC on-demand, TX reset/request events, and aggregate `IRQ_MASK`/`IRQ_MASK_2` enable bits.
- PMA macros cover lane/supervisor override inputs and outputs, supervisor PMA input status, TX/RX PMA input/output handoff, lane retune control, MPHY override input/output state, and RX adaptation override outputs.
- TX/RX control and PCS ATE groups mirror the RAWLANE0 tail: TX FSM timing and RX-detect permission fields, TX clock selection, DCC/continuous-status enables, OCLA/UPCS OCLA gates, RX FSM/rate-change/LOS/data-enable controls, RX OFFCAN/ADAPT continuous status, ATE RX/TX override inputs, MPLL loop bits, and RX/TX override output fields.

RAWLANE3 coverage is only the beginning of the next repeated lane pattern:

- `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN` is complete in this chunk and defines TX pstate, LPD, width, rate, MPLLB select, MPLL enable, override enable, master MPLL A/B state, master MPLL override enable, and async TX enable override value/enable bits.
- `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN_1` is partial. The chunk includes all visible shift definitions and masks through `DETRX_REQ_OVRD_VAL_MASK`, but masks for later fields continue after line 43872.

## Control Flow

There is no software control flow in the chunk. Runtime control flow is supplied by driver code that includes this header and uses the macros in register read, write, and read-modify-write sequences.

The implied usage pattern is:

1. Select the matching DPCS 3.1.4 register address from the companion offset/address header.
2. Use the `__SHIFT` macro to position a field value and `_MASK` to isolate or preserve that field.
3. Combine these constants with AMDGPU register helper APIs, usually field-setting or field-getting helpers.
4. Apply the correct RAWLANE instance and register group during link/PHY bring-up, calibration, interrupt handling, diagnostics, or low-power transitions.

The visible hardware programming flow is lane repeated rather than algorithmic. RAWLANE1 and RAWLANE2 each progress from PCS interface/override definitions into FSM status/control, IRQ status/clear/mask, PMA handoff/override, TX/RX control, and ATE override/test hooks. RAWLANE0 and RAWLANE3 are partial because of chunk boundaries.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They populate the preprocessor namespace with constants.

When consumed by driver code, the fields represent mutable or observable hardware state, including:

- PCS TX/RX lane state: reset/request, pstate, low-power detect, width, rate, MPLL selection/enable, master MPLL state, detect-RX request, TX/RX data enable, async TX enable/data, serial or parallel loopback, RX valid, and receiver adaptation signals.
- ATE and override state: per-field override values and override enables for rate, width, pstate, LPD, LOS LFPS, LOS threshold, VCO/ref load values, TX beacon, VBOOST, IBOOST level, DETRX request, and loopback/data controls.
- FSM state: fast calibration/adaptation status bits, startup and power-up milestones, continuous calibration/adaptation state, CR lock state, common calibration status, TX DCC state, and observation controls.
- IRQ state: per-event interrupt status bits, clear bits, and masks for RX/TX control events, adaptation requests/disables, phase-2 calibration, lane mode, loopback, and DCC on-demand signaling.
- PMA state: lane and supervisor override values/enables, PMA input/output handoff signals, TX/RX termination controls, retune state, MPHY state, PWM/asynchronous PMA control, and RX adaptation phase adjustment.
- TX/RX control state: FSM enable/rate-change bits, RX LOS mask counters, RX data-enable override timing/reference tracking, TX clock enable/selection, beacon wait timing, TX wait-for-MPLL-off timing, and RX-detect permissions across p-states.

Most registers are compact bitfields. Consumers must preserve unrelated bits during read-modify-write unless the hardware sequence explicitly allows a full register write. Reserved masks document occupied bit ranges but do not make those bits safe to program.

## Dependencies

This header segment depends on the rest of `dpcs_3_1_4_sh_mask.h` for include guards, file-level generated context, and the lane/register groups outside this chunk.

It also depends on companion AMD ASIC register headers for register offsets and addresses. This file gives masks and shifts only; it does not encode MMIO addresses, reset values, access modes, legal enumerated values, sequencing requirements, timing delays, polling conditions, or power-domain constraints.

Runtime consumers are AMDGPU DPCS/display PHY code and register helper macros that compose values from `_MASK` and `__SHIFT`. Meaningful call sites are expected around USB-C/DisplayPort PHY lane setup, link training, lane power management, RX/TX calibration, interrupt servicing, diagnostics, and ATE/test paths.

The chunk is generated data. The authoritative source for field legality and side effects is the hardware register database/specification plus surrounding AMDGPU driver code.

## Risks And Invariants

- Boundary incompleteness is real: line 41455 begins after the first `TX_FSM_CTL` RAWLANE0 shifts, and line 43872 stops before the rest of RAWLANE3 `TX_OVRD_IN_1` masks.
- Shift/mask pairing is mandatory. A field's `__SHIFT` and `_MASK` must come from the same register and RAWLANE instance.
- RAWLANE1 and RAWLANE2 repeat the same broad register pattern. Mechanical edits must preserve lane-specific prefixes and must not collapse the generated identifiers across lanes.
- Similar names differ by direction and interface layer, such as PCS vs PMA, TX vs RX, `OVRD_IN` vs `OVRD_OUT`, and IRQ status vs IRQ clear. Mixing them can compile cleanly while targeting the wrong hardware bit.
- Many fields are override-enable pairs. Setting an override value without the matching enable bit, or setting the enable with a stale value, can produce misleading hardware behavior.
- IRQ status, clear, and mask registers are distinct macro groups. The header does not state whether clear bits are write-one-to-clear or have other write semantics.
- Reserved masks such as `RESERVED_15_*` identify packed ranges but do not define safe values. Consumers should not infer writability from the presence of these macros.
- Masks use `L` suffix constants. Callers should preserve unsigned 16/32-bit register semantics when shifting, complementing, or combining high-bit masks.
- Generated-header mistakes are high impact because wrong masks or shifts would not necessarily fail compilation; they would alter PHY, calibration, or interrupt behavior at runtime.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the start of `DPCSSYS_CR2_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL`, including `TX_WAIT_MPLL_OFF_TIME`, p-state RX-detect permission shifts, and the preceding RAWLANE0 PMA groups.
- Earlier chunks are needed to determine whether RAWLANE0 has the same full PCS/FSM/IRQ/PMA pattern as RAWLANE1 and RAWLANE2.
- Next chunk is needed for the remaining masks of `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN_1`, including DETRX enable, VBOOST, IBOOST, TX beacon, and reserved masks.
- Later chunks are needed for the rest of RAWLANE3 PCS/FSM/IRQ/PMA/TX/RX control pattern and any following RAWLANE or DPCS system blocks.
- Companion offset/address headers are required to map these shift/mask macros to actual registers.
- Driver call sites are required to identify actively programmed fields, diagnostic-only fields, reserved-bit preservation rules, interrupt clear semantics, and required calibration/link-training order.
