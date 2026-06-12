# Chunk Research: chunk_c187f096ef6d_0032

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 76484-78913

## Scope

This chunk is part of a generated AMD NBIO 6.1 register shift/mask header. It contains C preprocessor constants only: no functions, types, storage objects, inline helpers, or runtime control flow. The constants define `__SHIFT` bit positions and `_MASK` values for Synopsys DWC E12MP PHY x4, namespace `DWC_E12MP_PHY_X4_NS_X4_1`, covering late RAWLANE1 fields, complete RAWLANE2 and most RAWLANE3 digital lane blocks, then the beginning of the shared `SUPX_DIG` block.

The visible registers are 16-bit field layouts for PCIe/SerDes PHY control and status. Most lane-local blocks repeat the same layouts across RAWLANE1, RAWLANE2, and RAWLANE3, while the `SUPX_DIG` section models shared reference clock, PLL, RTUNE, reset, level, and analog override interfaces.

## APIs And Constants

The exported API surface is a large set of macros named:

`DWC_E12MP_PHY_X4_NS_X4_1_<BLOCK>__<FIELD>__SHIFT`
`DWC_E12MP_PHY_X4_NS_X4_1_<BLOCK>__<FIELD>_MASK`

Consumers combine these constants with the companion register-address header and AMDGPU register access helpers to extract, construct, or update individual fields.

Major register families visible here:

- RAWLANE1 tail: PCS receive direction fields `RX_TXMAIN_DIR`, `RX_TXPOST_DIR`, `LANE_NUMBER`; FSM override/status/fast-calibration flags; AON analog offset, adaptation, RTUNE, slicer, common calibration, IRQ, PMA transfer, TX control, and RX control fields.
- RAWLANE2 complete visible block: PCS TX/RX override and PCS input/output fields, RX adaptation status/FOM, TX pre/main/post direction, lane number, FSM control/status/fast flags, AON offset/adaptation state, IRQ status/clear/mask, PMA override/handshake, TX clock/FSM control, and RX FSM/LOS/data-enable/continuous-status controls.
- RAWLANE3 parallel block: the same PCS, FSM, AON, IRQ, PMA, TX control, and RX control macro families as RAWLANE2 through `RX_CTL_ADAPT_CONT_STATUS`.
- Shared `SUPX_DIG`: ID code low/high, reference clock override input, MPLLA/B divider-clock override, MPLLA/B override inputs, supervisor RTUNE/resistance override input/output, level override, MPLLA/B ASIC input mirrors, shared ASIC input, level ASIC input, and the beginning of analog MPLLA override output.

Representative fields include `PSTATE`, `LPD`, `WIDTH`, `RATE`, `MPLL_EN`, `MPLLB_SEL`, master MPLL states, TX/RX reset and request overrides, `DETRX_REQ` and `DETRX_RESULT`, RX VCO/ref load override fields, LOS threshold, adaptation request/continuous controls, equalization values, FSM command/jump/status bits, AFE/DFE offset/adapt values, IRQ latch/clear/mask bits, lane/supervisor RTUNE handshakes, PLL enable/multiplier/bandwidth/SSC fields, reference-clock source controls, PHY reset, bandgap enable, and analog MPLLA output controls.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declarative and generated:

- A `//<REGISTER>` comment introduces each hardware register layout.
- `__SHIFT` definitions list each field's bit offset.
- `_MASK` definitions then list the corresponding field masks.
- Lane-local layouts are repeated with only the `RAWLANE<N>` prefix changing.

The conceptual hardware flow implied by the names is a PHY bring-up/control flow: PCS requests and overrides feed PMA handshakes; FSM status and fast flags describe calibration progress; AON registers expose analog/adaptation state; IRQ registers latch and clear RX events; shared `SUPX_DIG` registers coordinate reference clock, PLL, RTUNE, reset, and level controls. This header only names fields for those operations; it does not implement sequencing, polling, barriers, or read/modify/write behavior.

## State Model

The macros do not hold state. They describe bit positions for hardware state held in NBIO/DWC PHY registers.

State modeled in this chunk includes:

- Lane PCS state for TX/RX request, reset, power state, low-power detect, width, rate, adaptation enables, VCO/ref load values, equalizer controls, and lane numbering.
- Lane FSM state and controls, including jump address/enable, command start, override enable, current state, command-ready, ALU flags, wait counter state, read/write mask disable flags, and fast-path calibration/adaptation flags.
- Lane AON analog state, including AFE/DFE IDAC/VDAC offsets, phase adjustment, coarse PLL tuning, RTUNE values, initial power-up done, RX adaptation results, DFE taps, slicer controls, and common calibration status.
- Lane IRQ state for reset, request, rate, pstate, adaptation request, adaptation disable, associated clear bits, and interrupt masks.
- Lane PMA/PCS handshake state for MPLLA/MPLLB enable/state, TX/RX request/reset override, ACKs, RTUNE request, and supervisor input/output handshakes.
- Shared SUPX state for ID code, reference clock enable/source/divide, PHY reset, burn-in/powerdown tests, RTUNE/resistance request/ack handshakes, MPLLA/MPLLB state, bandgap enable, PLL configuration, level controls, and analog PLL output override state.

## Dependencies

This header depends only on the C preprocessor, but it is useful only when paired with:

- Companion AMDGPU ASIC register address headers that define the offsets for the same `DWC_E12MP_PHY_X4_NS_X4_1_*` registers.
- AMDGPU/NBIO register access helpers that know the access path, register width, locking, and ordering rules for these PHY registers.
- Hardware documentation or generated register database semantics for reset values, read-only/write-only status, write-one-to-clear IRQ bits, calibration timing, and side effects.

The semantic dependencies are the Synopsys DWC E12MP PCIe PHY register model and AMD NBIO 6.1 integration. This chunk does not show the C call sites that consume the masks.

## Risks And Edge Cases

- Boundary risk: line 76484 starts after RAWLANE1 `RX_TXPRE_DIR`; complete RAWLANE1 PCS RX output/adaptation direction analysis needs the previous chunk.
- Boundary risk: line 78913 stops inside `SUPX_DIG_ANA_MPLLA_OVRD_OUT`; the remaining masks for MPLLA analog override and the following MPLLB analog override register are outside this chunk.
- Generated repetition drift is high impact. RAWLANE2 and RAWLANE3 are expected to mirror each other closely, and RAWLANE1 mirrors the same later subfamilies. A single wrong shift or mask can silently corrupt PHY register programming.
- Many fields are single-bit enables or write-sensitive override selectors. Incorrect writes to reset, request, PLL, RTUNE, reference-clock, adaptation, or IRQ-clear fields can disrupt link bring-up, calibration, power transitions, or interrupt behavior.
- The `_MASK` constants use `L` suffixes and assume consumers apply the matching shift/mask pair with the correct register width. Treating these as wider unrelated fields or mixing lane prefixes can produce valid C expressions with wrong hardware behavior.
- Reserved masks are exposed for many registers. Driver code should preserve reserved bits according to the access protocol rather than blindly writing the mask values from this header.
- IRQ clear fields are named separately from IRQ status and mask fields, but the header does not state clear semantics. Consumers must know whether fields are write-one-to-clear, self-clearing, or require ordered reads/writes.
- PLL and analog calibration fields may have timing or sequencing constraints not visible here; this header cannot validate safe ordering.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of the RAWLANE1 PCS RX block, including `RX_PCS_OUT`, `RX_ADAPT_ACK`, `RX_ADAPT_FOM`, and `RX_TXPRE_DIR` immediately before line 76484.
- Next chunk: needed to finish `SUPX_DIG_ANA_MPLLA_OVRD_OUT` masks and continue into `SUPX_DIG_ANA_MPLLB_OVRD_OUT` and later shared PHY definitions.
- Companion address header: required to map these shift/mask names to actual register offsets.
- Consumer code: not visible in this chunk, so the concrete AMDGPU paths for PHY initialization, PLL programming, RX adaptation, interrupt handling, reset, and power management remain unresolved.
