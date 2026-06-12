# Chunk Research: chunk_3c12892284f4_0048

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 115541-118213

## Scope

This chunk is a generated AMD DPCS 4.2.3 register shift/mask header slice. It contains only preprocessor constants and grouping comments: 2,002 `#define`s and 665 `//REGISTER` or `// addressBlock` comments in the requested range. There are no functions, types, include directives, conditionals, or executable statements.

Most visible definitions are `REGISTER__FIELD__SHIFT` constants for C20 PHY CR0 and CR1 register fields. A short middle section contains 19 `_MASK` constants for lane PIPE LPC PHY VDR and recalibration fields; those masks belong to address-blocks that are otherwise mostly shift definitions in adjacent chunks.

The range starts in the middle of `C20_PHY_CR0_RAWLANEX_DIG_RX_PCS_XF_OVRD_IN_3`, with only `LOOPBACK_SEL`, `LOOPBACK_SEL_OVRD_EN`, and the reserved high bit visible. The range ends exactly at the last shift in `C20_PHY_CR1_SUP_DIG_ANA_XF_MPLLB_ANA_CREG00`; the following `MPLLB_ANA_CREG01` group begins after this chunk.

## APIs And Data Contract

The API surface is the generated macro namespace consumed by AMDGPU register helper macros. Each definition maps a hardware register field token to either a low-bit position or, for the small PIPE subsection, an already-positioned mask.

Primary contracts visible here:

- `REGISTER__FIELD__SHIFT` gives the bit offset of `FIELD` inside `REGISTER`.
- `REGISTER__FIELD_MASK` gives the shifted bit mask for `FIELD`.
- Register comments group consecutive field definitions and must match generated address-definition headers that provide the register addresses or indices.
- Names use the generated DPCS C20 PHY hierarchy: `C20_PHY_CR0_RAWLANEX_*`, `C20_PHY_CR0_RAWLANEAONX_*`, `C20_PHY_LANE{0,1}_PIPE0_UPCSLANE_PIPE_LPC_PHY_*`, and `C20_PHY_CR1_SUP_DIG_*`.

Representative fields include:

- `C20_PHY_CR0_RAWLANEX_DIG_RX_PCS_XF_IN_1__PSTATE__SHIFT`, `DATA_EN`, `INVERT`, `CDR_SSC_EN`, `ADAPT_REQ`, and `MARGIN_IQ` for raw lane RX PCS inputs.
- `C20_PHY_CR0_RAWLANEX_DIG_RX_IRQ_CTL_IRQ_MASK__RX_MARGIN_*_IRQ_MSK__SHIFT` and matching clear/status groups for RX margining interrupts.
- `C20_PHY_CR0_RAWLANEX_DIG_FSM_SKIP_RX_*__SHIFT` flags controlling or reporting firmware FSM fast/skip behavior for RX/TX calibration phases.
- `C20_PHY_CR0_RAWLANEAONX_DIG_TX_MPLLA_DCC_*` and `MPLLB_DCC_*` fields for always-on TX DCC calibration banks and aggregate done/status fields.
- `C20_PHY_CR0_RAWLANEAONX_DIG_RX_ADPT_*_BANK_{0,1}` fields for RX adaptation result banks, DFE tap offsets, IQ, reference error, and adaptation-done status.
- `C20_PHY_CR1_SUP_DIG_MPLLA_*`, `MPLLB_*`, `RTUNE_*`, and `ANA_XF_*` fields for supervisor PLL, spread-spectrum, resistor tuning, and analog crossbar control.

These constants are normally accessed indirectly through token-pasting helpers such as `REG_SET`, `REG_GET`, `REG_SET_N`, `FN`, `FD`, or `CGS_REG_FIELD_SHIFT/MASK` style macros elsewhere in the AMD driver. The chunk itself does not read or write registers.

## Register Families Covered

The first visible block continues raw-lane CR0 RX PCS/FW metadata:

- RX PCS override and input/output handshakes, including reset, request, P-state, low-power detect, data enable, invert, CDR SSC, adaptation request/in-progress, margin IQ/VDAC, recalibration bank selection, loopback, context selection, and ACK.
- RX PCS context configuration for EQ attenuation, VGA, CTLE offset/boost/pole/zero, AFE rate/bias/VCM, DFE tap1, adaptation mode, margin delta, CDR VCO config, DCC range, rate/width, signal-detect thresholds, termination control, continuous adaptation/offcan, and unique ID.
- RX FW crossbar overrides, inputs, outputs, adaptation ACK/FOM, TX pre/main/post direction hints, and RX clock control.

The next block is raw-lane RX interrupt and control metadata:

- IRQ masks, enable flags, status bits, and clear bits for reset, request, rate, P-state, adaptation request/disable, termination control, margin IQ/VDAC start, margin error clear, margin init/finish, and global margin events.
- RX control/status registers for termination code, offcan/adapt continuous status, adaptation mode/selection, PPM drift, CDR detector status, PMA misc control, adaptation FOM/reference errors, IQ left/right, phase-adjust linear/map update controls, margin deltas/status/error, FSM control, rate IRQ ACK, and IQ code read/write paths.
- RX PMA crossbar input/output and override fields.

The largest middle block covers CR0 firmware FSM and always-on lane state:

- Firmware FSM override, jump bank, control, breakpoints, address/status monitors, firmware configuration stage, scratch registers, CR lock, debug registers, and fast/skip flags.
- TX always-on firmware states, SRAM recording controls, CCA counters, startup/continuous algorithm controls, fast flags, high-power protection and transceiver-mode overrides, initial power-up done, MPLLA/MPLLB DCC banks, calibration-done banks, DCC code readbacks, calibration bank select, and TX input state.
- RX always-on startup/continuous algorithm controls, fast flags, VGEN/signal detect/AFE/reference offsets, DFE and DCC bank values, IQ calibration ranges and results, RX DCC aggregate codes, IQ control, adaptation limits, adaptation banks 0 and 1, TX equalization direction/threshold controls, adaptation controls 0 through 28, margin range, CDR detector/recovery controls, overrides, signal-detect filters, PMA overrides, and RX input/output state.

Two short PIPE LPC PHY address blocks expose lane 0 and lane 1 mask constants:

- `c20_phy_lane0_pipe0_rdpcspipemsgbusind` and `c20_phy_lane1_pipe0_rdpcspipemsgbusind` contain `_MASK` entries for VDR override, TX pre/main/post overrides, HDP variants, recalibration bank/force/skip, deskew enable, and recalibration override fields.
- These are the only `_MASK` definitions counted inside this line range; the corresponding shifts and most surrounding PIPE fields are outside the requested slice.

The final CR1 supervisor block covers common PLL, clock, tuning, power, and analog interface metadata:

- ID code, refclk override, MPLLA/MPLLB div-clock and HDMI overrides, MPLLA/MPLLB override inputs, bandwidth, VCO, and SSC override/input fields.
- ASIC input/output mirrors for PLL, div-clock, generic ASIC, level, TX termination offsets, and MPLLB calibration state.
- RTUNE debug/config/status, RX/TX termination set/stat/code fields, and fast flags.
- Clock/reset background and ref power-up timing/status fields.
- MPLLA and MPLLB power-control calibration, status, power-up timing, tune, skip-cal tune, FSM configuration, SSC output/ramp/config fields.
- Analog crossbar status/output and override fields for BG, REF, supervisor VREF, MPLLA/MPLLB output/PMIX control, RTUNE, supervisor analog CREGs, and MPLLA/MPLLB analog CREG fields through `MPLLB_ANA_CREG00`.

## Control Flow

There is no local control flow in this chunk. Runtime control flow is created by code that includes this header and uses a register helper to combine:

1. A register address or index from a paired generated address header.
2. A field token that expands to this chunk's shift or mask macro.
3. A read, write, or read-modify-write helper that applies the shift/mask.
4. Hardware sequencing logic outside this header for power, reset, PLL, CDR, DCC, adaptation, IRQ, margining, RTUNE, and firmware FSM operations.

This file therefore provides compile-time bitfield metadata only. It does not encode polling rules, delays, write-one-to-clear behavior, reset ordering, lock checks, or hardware ownership.

## State And Semantics

The state represented here is hardware register layout rather than software storage. Field names show several semantic categories:

- `*_OVRD_EN`, `*_OVRD_VAL`, and paired override fields select whether software forces a value over normal PHY/FW/ASIC behavior.
- `RESET`, `REQ`, `ACK`, `PSTATE`, `LPD`, `DATA_EN`, `CLK_EN`, `PWRUP_TIME`, `PWR_GOOD`, and `INIT_PWRUP_DONE` fields participate in power, clock, and handshake state.
- `MARGIN_*`, `RECAL_*`, `CAL_*`, `DCC_*`, `IQ_*`, `AFE_*`, `CTLE_*`, `VGA_*`, `DFE_*`, `CDR_*`, `DPLL_*`, `MPLLA_*`, and `MPLLB_*` fields map to PHY calibration, adaptation, PLL, and signal integrity controls.
- `IRQ_*`, `*_IRQ_CLR`, `*_STATUS`, `*_STAT`, `*_DONE`, `*_ERR`, and `DEBUG` fields are readback, sticky status, clear, or diagnostic surfaces depending on the hardware register definition.
- `RESERVED_*` fields explicitly mark unused bit ranges. Their presence in the header does not imply they are safe for arbitrary writes.

Because most macros in this slice are shifts without local masks, consumers depend on matching `_MASK` definitions elsewhere in the same file. If a shift and mask pair diverge across chunks, register helpers can silently write or decode the wrong bits.

## Dependencies

This chunk depends on the surrounding header for file guard, license, and the rest of the generated macro set. It also depends on paired generated address headers for the actual DPCS register offsets or indirect indices; this slice only defines field layout.

Visible dependencies and consumers are external:

- AMDGPU display and common register helpers that paste `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
- DPCS 4.2.3 PHY programming code that selects CR0 raw lane, lane PIPE, and CR1 supervisor address blocks.
- Hardware/firmware documentation or generator input that defines whether each field is read-only, write-only, write-one-to-clear, sticky, self-clearing, reserved, or sequence-sensitive.
- Adjacent chunks in this same oversized header for the corresponding mask definitions and for groups that begin before or after this range.

The address-block comments visible in this chunk are:

- `c20_phy_lane0_pipe0_rdpcspipemsgbusind`
- `c20_phy_lane1_pipe0_rdpcspipemsgbusind`
- `c20_phy_cr1_rdpcspipecrind`

## Risks And Edge Cases

- The chunk begins mid-register. The previous lines are needed for the `C20_PHY_CR0_RAWLANEX_DIG_RX_PCS_XF_OVRD_IN_3` group comment and earlier `MARGIN_VDAC`, recalibration, and possibly related field definitions.
- The chunk is mostly shift-only. The matching masks for these fields are not visible here, so a standalone verifier cannot prove that each mask width and shift position align.
- The 19 mask constants in the PIPE LPC PHY subsection appear without the corresponding shift constants in this chunk. Consumer code using those fields needs both halves from adjacent ranges.
- Override pairs are sequence-sensitive. Enabling `*_OVRD_EN` without programming the intended paired value can force reset, clock, EQ, PLL, margining, RTUNE, or calibration state unexpectedly.
- Interrupt clear fields are named but not semantically typed. Whether a field is write-one-to-clear, read-clear, self-clearing, or level-sensitive is not encoded in the macro.
- Reserved fields are represented by shifts or masks. Code that writes full-register literals can accidentally set reserved bits unless it preserves hardware reset values.
- Calibration, CDR/DPLL, MPLLA/MPLLB, DCC, RTUNE, power, and firmware FSM fields likely require ordering, settling time, and status polling that this generated metadata cannot express.
- Generated-header drift is high impact: a typo in a register token breaks macro expansion, while an incorrect numeric shift or mask can produce compile-clean but hardware-corrupting writes.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of `C20_PHY_CR0_RAWLANEX_DIG_RX_PCS_XF_OVRD_IN_3`, including its register comment and earlier field definitions.
- Adjacent mask regions: needed for the `_MASK` partners corresponding to most `__SHIFT` macros in this range.
- Adjacent shift regions: needed for the `__SHIFT` partners corresponding to the lane 0 and lane 1 PIPE LPC PHY `_MASK` definitions visible here.
- Next chunk: needed for `C20_PHY_CR1_SUP_DIG_ANA_XF_MPLLB_ANA_CREG01` and later MPLLB analog CREG fields that continue the CR1 analog block after line 118213.
- Paired address headers and consumer code are required to determine actual register addresses, access method, sequencing, and read/write semantics for the fields documented here.
