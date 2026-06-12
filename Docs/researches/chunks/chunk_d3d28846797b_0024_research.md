# Chunk Research: chunk_d3d28846797b_0024

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 54822-57219

## Scope

This chunk is a generated AMD DPCS 4.2.0 register bitfield mask/shift header segment. It contains only C preprocessor constants: no functions, structs, enums, storage, or executable control flow. The constants form the field-level API used by driver code or generated register access helpers to pack and unpack 16-bit DPCS register fields.

The range covers:

- The RX-side PCS/PMA/FSM/IRQ/TX/RX control tail for `DPCSSYS_CR2_RAWLANE2`.
- A nearly complete matching block for `DPCSSYS_CR2_RAWLANE3`.
- The beginning of `DPCSSYS_CR2_RAWAONLANE0`, through the first fields of `DIG_RX_OVRD_OUT_1`; the next chunk continues that register.

## APIs And Register Groups

The public interface in this chunk is the macro naming contract:

- `DPCSSYS_CR2_<block>__<field>__SHIFT` gives the right-shift amount for a field.
- `DPCSSYS_CR2_<block>__<field>_MASK` gives the unshifted bit mask for that field.
- Most registers are 16-bit logical registers, with masks generally bounded by `0x0000FFFFL`.

Major `RAWLANE2` groups visible here:

- `DIG_PCS_XF_RX_*`: RX override/input/output handshake and adaptation fields, including rate, width, pstate, low-power detect, reset/request overrides, LOS threshold, AFE/DFE adaptation enables, VCO/ref load values, RX PCS input EQ fields, ACK/FOM, TX pre/main/post direction fields, lane number, reserved registers, ATE overrides, TX/RX termination controls, and phase-2 calibration fields.
- `DIG_FSM_*`: lane finite-state-machine override and status fields, fast-path RX/TX calibration controls, common calibration status, lock state, DCC flags/status, OCLA debug fields, TX EQ update flag, and RX IQ phase offset.
- `DIG_IRQ_CTL_*`: interrupt status, clear, and mask bitfields for RX reset/request/rate/pstate/adaptation/phase-2 events, lane mode and loopback changes, DCC on-demand, and TX reset/request events.
- `DIG_PMA_XF_*`: PMA lane/supervisor/TX/RX override and status fields, including PCLK change ACK, TX disable/deemphasis/boost/termination/common-mode controls, RX PMA controls, rtune status, MPHY state, and RX adaptation output.
- `DIG_TX_CTL_*` and `DIG_RX_CTL_*`: compact TX/RX control and debug fields for TX reset/enable/DCC, TX clock enables, RX reset/enable/LOS mask, RX data enable override, OFFCAN/adaptation continuous status, and UPCS OCLA selection.
- Additional ATE and master-MPLL loop override registers near the end of the `RAWLANE2` block.

Major `RAWLANE3` groups visible here mirror `RAWLANE2`:

- `DIG_PCS_XF_TX_*` and `DIG_PCS_XF_RX_*` provide TX/RX PCS override, PCS input, output ACK, lane loopback, async data, data-enable, adaptation, EQ, termination, and ATE controls.
- `DIG_FSM_*`, `DIG_IRQ_CTL_*`, `DIG_PMA_XF_*`, `DIG_TX_CTL_*`, and `DIG_RX_CTL_*` repeat the same lane-local FSM, interrupt, PMA, TX, and RX control layout with the `RAWLANE3` prefix.
- `DIG_PCS_XF_TX_OVRD_IN_2` is the final complete `RAWLANE3` register in this chunk and contains serial loopback, TX data enable, and TX async data override fields.

`RAWAONLANE0` begins at line 56897 and exposes always-on lane status/control fields:

- Analog/RX adaptation readings: AFE attenuation/CTLE IDAC offsets, IQ adaptation, adaptation FOM/done, DFE offsets/ref levels/taps, phase adjust, MPLLA/MPLLB coarse tune, ATT/VGA/CTLE adaptation, slicer control.
- Power/calibration state: `INIT_PWRUP_DONE`, common MPLL/RCAL init/done status, MPLL disable controls.
- Fast calibration flags: `FAST_FLAGS` and `FAST_FLAGS_2` for RX startup/adapt/AFE/DFE/bypass/ref/IQ, supervisor, TX common-mode/RX detect, RX power/VCO, continuous calibration/adaptation, DCC/VPHUD/VREF, skip TX rtune, and signal-detect calibration.
- Generic adaptation controls `ADPT_CTL_0` through `ADPT_CTL_7`, each exposing the full 16-bit `VAL` field.
- TX/RX disable override, RX LOS mask count, signal-detect filter control, and RX stats fields.
- `DPCSSYS_CR2_RAWAONLANE0_DIG_RX_OVRD_OUT_1` starts at line 57216 but is incomplete in this chunk; only its first three shift definitions are visible.

## Control Flow

There is no runtime control flow in this chunk. Hardware sequencing is implied by register naming:

- Override registers pair `*_OVRD_VAL` fields with `*_OVRD_EN` fields. Driver code must set the value and enable bit consistently when forcing PCS/PMA/ATE behavior.
- Handshake/status registers expose `REQ`, `ACK`, `DONE`, `INIT`, `LOCK`, `IRQ`, and `IRQ_CLR` fields. Consumers are expected to write request/clear bits and poll or handle corresponding status/acknowledge bits.
- IRQ status/clear/mask registers follow a parallel naming pattern. Mask constants must line up with status and clear constants for the same event name.

## State

The chunk has no software state. It describes hardware state encoded in DPCS register bits:

- Lane power and link state: `PSTATE`, `LPD`, `RESET`, `REQ`, `RATE`, `WIDTH`, `MPLL_EN`, `MPLLB_SEL`, master MPLL state, and disable bits.
- RX adaptation and calibration state: AFE/DFE adaptation enables, adaptation requests/continuous modes, FOM/done bits, EQ fields, DFE tap values, CTLE/ATT/VGA values, IQ/phase data, VCO/ref load values, and fast calibration flags.
- TX state: TX reset/request, TX disable/data enable/async data, VBOOST/IBOOST, beacon, detect-RX request/result, deemphasis, TX common mode, TX DCC status, and TX EQ update.
- PMA and lane status: PMA ACK/EN/disable, PCLK change ACK, rtune ACK, MPHY power states, lane XCVR mode, signal detect/filtering, LOS mask count, and VREF/squelch stats.
- Interrupt state: one-bit event, clear, and mask fields for RX, TX, adaptation, lane mode, loopback, phase-2 calibration, and DCC events.

## Dependencies

This header depends only on the C preprocessor and its include guard defined earlier in the file. It should be paired with the corresponding DPCS address header that defines register offsets; this chunk supplies only field positions and masks.

No direct uses of representative macros from this chunk were found with a repository-wide `rg` search, which suggests this file is either included for generated accessor compatibility, consumed indirectly by macros not searched here, or retained as part of a complete ASIC register header set.

The naming and layout depend on cross-file AMD GPU register conventions:

- Address headers provide register addresses.
- Accessor helpers normally combine address macros, `__SHIFT`, and `_MASK` macros for read-modify-write operations.
- Neighboring chunks define the immediately preceding `RAWLANE2` TX fields and the continuation of `RAWAONLANE0_DIG_RX_OVRD_OUT_1` and later always-on lane registers.

## Risks

- Bitfield drift is the main risk. A wrong shift or mask silently targets the wrong hardware bit and can break link training, calibration, interrupts, power sequencing, or test overrides.
- `RAWLANE2` and `RAWLANE3` are intentionally repetitive. Manual edits could easily update one lane and not the other, causing lane-specific behavior differences.
- Many fields are override value/enable pairs. Using a value mask without the matching enable mask, or leaving an enable asserted, can force hardware away from normal PCS/PMA control.
- Reserved masks are present and should not be treated as writable feature bits. Read-modify-write users must preserve reserved bits according to the hardware programming model.
- Interrupt clear fields may be write-sensitive. Confusing status, clear, and mask macros with the same event names can drop interrupts or leave them masked.
- The chunk boundary cuts through `DPCSSYS_CR2_RAWAONLANE0_DIG_RX_OVRD_OUT_1`, so any per-register analysis must merge the continuation from the next chunk before treating that register as complete.

## Unresolved Cross-Chunk References

- The start of the line range follows `DPCSSYS_CR2_RAWLANE2_DIG_PCS_XF_TX_PCS_OUT`; the preceding chunk contains the beginning of the `RAWLANE2` TX PCS override/input sequence and should be consulted for complete lane-2 TX coverage.
- `DPCSSYS_CR2_RAWAONLANE0_DIG_RX_OVRD_OUT_1` begins here but continues past line 57219. The complete field/mask pair set is unresolved in this chunk.
- The `RAWAONLANE0` block likely continues with more RX override outputs and always-on lane registers after this range.
- The semantic meaning of enumerated field values for multi-bit fields such as `RATE`, `WIDTH`, `PSTATE`, EQ gains, DFE taps, fast flags, and MPHY state is not defined in this mask header; it must come from hardware documentation or higher-level driver code.
