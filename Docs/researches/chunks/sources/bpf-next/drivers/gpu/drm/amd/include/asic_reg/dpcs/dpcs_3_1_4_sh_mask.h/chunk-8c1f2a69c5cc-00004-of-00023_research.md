## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

Partial header chunk containing AMD DPCS 3.1.4 register field shift and mask macros. The visible code is entirely preprocessor definitions for 16-bit hardware register fields, following the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The chunk starts mid-definition and ends truncated, so file guards, includes, address definitions, and later lanes/registers are not visible.

Purpose: provide bit positions and masks for AMDGPU display/PHY DPCS register programming. These constants let driver code pack, extract, or update individual hardware fields without hard-coded bit literals.

Important symbol families visible:

- `DPCSSYS_CR0_RAWLANE0_*`, `RAWLANE1_*`, `RAWLANE2_*`: per-lane register field definitions. Lane 0 is already in progress at chunk start; lanes 1 and 2 are substantially covered.
- `DIG_PCS_XF_*`: PCS transfer/control fields for TX/RX override inputs/outputs, PCS inputs/outputs, loopback controls, lane numbering, adaptation status/FOM, EQ, termination, phase calibration, and ATE override paths.
- `DIG_PMA_XF_*`: PMA-side lane override, supervisor/MPLL state, TX/RX request/reset/data enable overrides, RTUNE handshake, MPHY PWM/async/termination override, and RX adapt phase-map override fields.
- `DIG_FSM_*`: FSM override, memory/status monitor, fast calibration/adaptation flags, common calibration status, lock bits, OCLA controls, TX DCC status, and RX IQ phase offset.
- `DIG_IRQ_CTL_*`: per-lane interrupt status, clear, and mask bits for RX/TX reset/request, rate, pstate, adapt request/disable, lane transceiver mode, phase-2 calibration, loopback, and DCC-on-demand events.
- `DIG_TX_CTL_*` / `DIG_RX_CTL_*`: TX/RX FSM enables, clock control, LOS/data-enable timing, continuous adaptation/off-cancellation status, and OCLA enable masks.

Configuration style: fields are mostly 1-bit flags, but several multi-bit values appear:

- `RATE`, `WIDTH`, `PSTATE`, `LPD`, `MPLLB_SEL`, `MPLL_EN` for link mode/control.
- RX equalization fields such as `EQ_ATT_LVL`, `EQ_VGA1_GAIN`, `EQ_VGA2_GAIN`, `EQ_CTLE_BOOST`, `EQ_CTLE_POLE`, `EQ_DFE_TAP1`.
- PLL/load fields such as `VCO_LD_VAL`, `REF_LD_VAL`, `VCO_LOWFREQ`.
- FSM jump address/status fields such as `FSM_JMP_ADDR` and `STATE`.
- IRQ mask registers that aggregate many interrupt mask bits into one 16-bit register.

Dependencies: no C functions, types, or include dependencies are visible in this chunk. The macros depend only on the C preprocessor and integer literal semantics. The `L` suffix on masks makes them long integer constants, which matters for expression type promotion in register manipulation code.

Integration role: this header is likely consumed by AMDGPU display/link training and PHY-control code alongside matching register address headers. Driver code would combine these masks/shifts with read-modify-write helpers to program DPCS raw lane registers for initialization, power-state transitions, calibration, debug override, ATE/test flows, and interrupt handling.

Risks:

- These constants are ABI/hardware-contract sensitive. A wrong shift or mask can program the wrong hardware bit, potentially breaking display link bring-up, power transitions, calibration, or interrupt handling.
- Many lane definitions are near-duplicates. Copy/paste drift between `RAWLANE0`, `RAWLANE1`, and `RAWLANE2` is a realistic maintenance risk.
- Reserved masks are defined explicitly; callers must avoid writing arbitrary values into reserved bits unless the register access helper preserves them.
- The chunk is partial and truncated, so completeness and consistency across all lanes cannot be verified from this view alone.
- Some similarly named fields differ by context, for example PCS vs PMA `*_OVRD_IN`, `*_OVRD_OUT`, `*_PCS_IN`, and `*_PMA_IN`; using the wrong macro family would compile but target the wrong register layout.

Study notes:

- Treat the prefix as a hierarchy: `DPCSSYS_CR0` → `RAWLANE#` → block (`DIG_PCS_XF`, `DIG_PMA_XF`, `DIG_FSM`, `DIG_IRQ_CTL`) → register → field.
- For multi-bit fields, use both mask and shift together; do not assume mask width from the field name.
- Compare lane groups when changing generated register headers. Visible lane 1 and lane 2 definitions mostly mirror each other for PCS/PMA/FSM/IRQ blocks.
- Interrupt handling appears split into status, clear, and mask registers, with a secondary TX mask register (`IRQ_MASK_2`) for TX reset/request.
- Calibration/adaptation control is broad: RX AFE/DFE, VCO, reference level, IQ, continuous calibration/adaptation, and phase-2 calibration all have visible register fields.
