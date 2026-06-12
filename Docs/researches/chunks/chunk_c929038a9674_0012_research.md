# Chunk Research: chunk_c929038a9674_0012

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 26735-29145

## Scope

This chunk is a generated AMD DPCS 4.2.3 register bitfield header slice. It contains only preprocessor constants: for each register block, `__SHIFT` macros identify bit positions and `_MASK` macros identify the corresponding field masks. There are no C functions, types, executable statements, storage definitions, or runtime initialization paths in this range.

The exposed API is therefore the macro namespace consumed by AMDGPU register-access code elsewhere. The macros encode the layout of 16-bit DPCS CR1 lane registers for:

- The tail of `DPCSSYS_CR1_LANE1_DIG_TX_PWRCTL` timing and TX DCC DAC controls.
- Lane 1 digital RX power, VCO calibration, CDR/DPLL, RX adaptation, RX statistics, MPHY, digital-to-analog override, and direct analog TX/RX register fields.
- Lane 2 digital ASIC ingress/egress and override interfaces.
- Lane 2 TX power, timing, DCC DAC, clock alignment, and LBERT fields.
- Lane 2 RX power, VCO calibration, alignment, LBERT, CDR, and DPLL fields up to `DPCSSYS_CR1_LANE2_DIG_RX_DPLL_FREQ_BOUND_1`.

## APIs And Register Groups

The macros follow a stable naming contract:

- `DPCSSYS_CR1_LANE*_...__FIELD__SHIFT` gives the right shift needed to place or extract `FIELD`.
- `DPCSSYS_CR1_LANE*_...__FIELD_MASK` gives the masked bit range for `FIELD`.
- Most masks are 16-bit values with an `L` suffix, matching the CR register width represented in this generated header.
- `RESERVED`, `RESERVED_*`, `NC*`, and `RSVD_*` fields are documented as masks and shifts too, but callers should generally preserve or avoid writing those bits unless hardware documentation says otherwise.

Major lane 1 API groups in this chunk:

- `LANE1_DIG_TX_PWRCTL`: `TX_PWRUP_TIME_5` plus DCC bank/DAC address, data, control, range, selection, request/update, and acknowledgement fields.
- `LANE1_DIG_TX_CLK_ALIGN` and `LANE1_DIG_TX_LBERT`: TX FIFO/2UI shift controls and TX LBERT mode, trigger, and pattern fields.
- `LANE1_DIG_RX_PWRCTL`: RX P-state definitions for `P0`, `P0S`, `P1`, and `P2`, plus RX power-up timing fields for AFE, vreg, clock, fast-start, rate, CDR, deserializer enable, and deserializer disable.
- `LANE1_DIG_RX_VCOCAL`: VCO calibration controls, timing, status, final counter, VCO correctness, VCO up, and DPLL reset status fields.
- `LANE1_DIG_RX_CDR` and `LANE1_DIG_RX_DPLL`: CDR phase detector, SSC counts, gain overrides, CDR status, DPLL frequency, and upper/lower frequency bounds.
- `LANE1_DIG_RX_ADPTCTL`: adaptation configuration, thresholds, update modes, reset controls, ATT/VGA/CTLE/DFE status, slicer levels, DAC selection, and CR bank address/data fields.
- `LANE1_DIG_RX_STAT`: load values, data masks, match controls, statistic controls, sample counts, statistic counters, calibration comparator clock control, and statistic stop control.
- `LANE1_DIG_MPHY`: PWM polarity, low-speed termination, and PWM clock stable count fields.
- `LANE1_DIG_ANA_*` and `LANE1_ANA_*`: digital override/status views and direct analog TX/RX controls for TX clocks, data, reset, serial enable, equalization, DCC DAC, RX power, VCO, calibration, DAC, AFE, CTLE, scope, slicer, IQ phase, signal-detect, term codes, ATB measurement, and reserved analog registers.

Major lane 2 API groups in this chunk:

- `LANE2_DIG_ASIC_*`: lane loopback, TX/RX request, pstate, rate, width, data enable, low-power, reset, invert, detect-RX, disable, beacon, cursor, async, vreg bypass, HDMI mode, DC coupling, extended FIFO, MPHY mode, equalization, CDR/VCO, term, PWM, clock sync, master-lane, acknowledgement, valid, detection result, and OCLA fields.
- `LANE2_DIG_TX_PWRCTL`: TX P-state definitions for `P0`, `P0S`, `P1`, and `P2`, TX power-up timing `0` through `5`, and DCC bank/DAC controls.
- `LANE2_DIG_TX_CLK_ALIGN` and `LANE2_DIG_TX_LBERT`: same functional role as lane 1 TX clock alignment and TX LBERT fields.
- `LANE2_DIG_RX_PWRCTL`: RX P-state definitions and RX timing fields.
- `LANE2_DIG_RX_VCOCAL`: VCO calibration control, timing, and status fields.
- `LANE2_DIG_RX_RX_ALIGN`, `LANE2_DIG_RX_LBERT`, `LANE2_DIG_RX_CDR`, and `LANE2_DIG_RX_DPLL`: XAUI comma masking, RX LBERT control/error count, CDR controls/status, DPLL frequency, and DPLL frequency bounds.

## Control Flow

There is no local control flow. The effective control flow is in downstream users that combine these macros with MMIO/register helpers, usually by:

1. Reading a register value.
2. Clearing a `_MASK` bit range.
3. Shifting a field value by the paired `__SHIFT`.
4. Masking and writing the result back, or extracting a field by masking and shifting down.

This chunk indirectly participates in hardware control sequences for lane power transitions, RX/TX enablement, RX adaptation, CDR/VCO calibration, LBERT tests, DCC DAC updates, and ASIC override paths, but the sequencing rules are not encoded here.

## State

No software state is declared. The macros describe hardware state bits in DPCS CR1 lane registers:

- Power-state state: TX/RX P-state enable bits, reset bits, data/clock enables, serial enables, AFE/CDR/deserializer enables, low-power fields, and fast-start controls.
- Calibration state: VCO calibration controls/status, DCC DAC request/ack fields, RX adaptation thresholds/status, DFE tap status, calibration comparator/statistic counters, and analog calibration mux/DAC controls.
- Data-path state: TX/RX rate/width, polarity/invert, loopback, FIFO bypass/clock alignment, EQ cursor/tap settings, XAUI comma masking, CDR/DPLL phase/frequency settings, and LBERT control/error state.
- Override state: many `*_OVRD_EN`, `EN`, and direct analog override fields can force hardware-visible behavior instead of normal controller-driven behavior.

Because these are masks and shifts only, default values, reset values, access permissions, volatile behavior, write-one-to-clear semantics, and required delays are unresolved in this chunk.

## Dependencies

Local dependencies are limited to the C preprocessor. The file is expected to be included by AMDGPU display/PHY register programming code together with related generated register address headers.

External dependencies visible by naming:

- Consumers need the corresponding register address definitions for the same `DPCSSYS_CR1_LANE1` and `DPCSSYS_CR1_LANE2` register names; this chunk provides masks/shifts but not addresses.
- Register helper macros or functions elsewhere must use these constants consistently for read-modify-write operations.
- Hardware/firmware documentation is needed to interpret legal field values, reset values, access ordering, and side effects.
- Adjacent chunks provide the preceding lane 1 TX power timing fields and the following lane 2 RX adaptation/status/analog register fields.

## Risks

- The line range begins at `DPCSSYS_CR1_LANE1_DIG_TX_PWRCTL_TX_PWRUP_TIME_5`; earlier lane 1 TX P-state and power-up timing registers are outside this chunk. Any per-lane TX power sequence reconstructed from this chunk alone is incomplete.
- The line range ends after the `DPCSSYS_CR1_LANE2_DIG_RX_DPLL_FREQ_BOUND_1` masks and before `LANE2_DIG_RX_ADPTCTL_ADPT_CFG_0` fields are complete. Lane 2 RX adaptation is only visible as the next boundary and should be researched in the following chunk.
- Reserved and `NC` bit masks are exposed as ordinary macros. Downstream code could accidentally write reserved bits if it treats all defined masks as safe configuration surface.
- Several fields imply handshakes or one-shot updates, such as DCC DAC `REQ`/`ACK`, `*_SELF_CLEAR_DISABLE`, `*_UPD`, calibration start/done bits, statistic stop, and reset controls. This header does not specify ordering or polling requirements.
- Lane 1 and lane 2 have repeated but not identical coverage in this chunk. Lane 1 includes extensive RX adaptation/statistic/analog fields, while lane 2 starts at digital ASIC interfaces and only reaches early RX DPLL fields. A merged report should avoid assuming this chunk is symmetric.
- Hardware-facing names such as `FAST_*`, `SKIP_*`, `OVRD_*`, `RESET`, `DISABLE`, and calibration bypass/skip fields can materially change PHY behavior; incorrect values may cause link training, detection, or power-management failures.

## Unresolved Cross-Chunk References

- Preceding chunk: lane 1 `TX_PWRCTL_TX_PWRUP_TIME_0` through `_4` and likely earlier lane 1 TX P-state definitions are needed to complete the lane 1 TX power-control picture.
- Following chunk: lane 2 `DIG_RX_ADPTCTL_*`, RX statistic, MPHY, digital analog override, and analog TX/RX fields likely continue after line 29145.
- File-level context: include guards, generated-file provenance, register address macros, and any namespace/version comments are outside this slice.
- Runtime usage: no callers are present here; downstream AMDGPU code must be searched to identify which fields are actively programmed and which are generated-but-unused.
