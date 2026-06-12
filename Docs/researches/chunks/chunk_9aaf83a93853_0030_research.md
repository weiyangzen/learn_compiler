# Chunk Research: chunk_9aaf83a93853_0030

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 69144-71503

## Scope

This chunk is part of AMD's generated DPCS 4.2.2 register shift/mask header. It contains C preprocessor constants only: register-field `__SHIFT` values and matching bit `MASK` values. There are no functions, types, runtime branches, or direct register accesses in this range.

The covered region starts in the middle of the `DPCSSYS_CR3_LANE2_DIG_ASIC_RX_ASIC_IN_0` field list and proceeds through a large part of CR3 lane 2 digital/analog PHY definitions, then begins CR3 lane 3 definitions and ends inside `DPCSSYS_CR3_LANE3_DIG_RX_STAT_STAT_CTL1`.

## API Surface

The public API exposed by this chunk is macro names consumed by AMD display/PHY code together with offset headers such as `dpcs_4_2_2_offset.h`. Each logical register has one macro per field shift and one macro per field mask, using the pattern:

- `DPCSSYS_CR3_LANEx_<block>_<register>__<field>__SHIFT`
- `DPCSSYS_CR3_LANEx_<block>_<register>__<field>_MASK`

Major macro groups in this chunk:

- Lane 2 ASIC digital RX/TX interface fields: `DIG_ASIC_RX_ASIC_IN_0`, `RX_ASIC_IN_1`, RX EQ, RX CDR/VCO ASIC inputs, RX ASIC output, RX override input, TX override input/output, and OCLA.
- Lane 2 TX power and calibration fields: TX pstate P0/P0S/P1/P2 controls, TX power-up timing, DCC CR bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT controls.
- Lane 2 RX power, calibration, and status fields: RX pstate P0/P0S/P1/P2 controls, RX power-up timing, VCO calibration controls/timing/status, XAUI common mask, RX LBERT, CDR controls/status, DPLL frequency and bounds, adaptation configuration/status/reset, slicer/DAC controls, and RX statistics/match/counter controls.
- Lane 2 digital analog override/status fields: TX/RX override outputs, termination-code overrides, TX EQ overrides, RX control/power/VCO/calibration/DAC/AFE/CTLE/scope/slicer controls, analog status, MPHY, signal-detect, and TX DCC DAC override outputs.
- Lane 2 analog PHY fields: TX override measurement/power/alt-bus/ATB/DCC/termination/misc/reserved registers, plus RX clock/CDR/slicer/power/squelch/calibration/ATB/force/reserved registers.
- Lane 3 opening subset: ASIC lane override/input/output, TX ASIC inputs/outputs, RX ASIC output, TX override input/output, TX pstate and timing controls, TX DCC controls, TX clock alignment, TX LBERT, and the start of RX statistics controls.

## Control Flow

There is no executable control flow. Compile-time consumers use these constants to construct or decode register values, typically by shifting values by `__SHIFT` and masking with the matching `_MASK`. Runtime sequencing is therefore external to this file and must be inferred from driver code that includes the header and from the sibling offset header that maps register names to addresses.

Implicit hardware sequencing visible from names includes:

- TX/RX pstate control fields split per power state, including reset, reference generation, clock enable, serial/data enable, RX detect, DCC compensation, and voltage boost allowances.
- Request/acknowledge handshakes for ASIC and DAC paths, such as `REQ`, `ACK`, `CTRL_UPD`, `RANGE_UPD`, and `BIN_HOT`.
- RX adaptation/statistics flows, with configuration registers, status readbacks, sample counters, match controls, and stop/pause/valid-loss controls.
- Override-enable patterns, where a value field is paired with an override-enable field, indicating hardware can either use normal control logic or forced debug/bring-up values.

## State

State represented by these macros is hardware register state, not software-owned memory. The fields are mostly 16-bit masks encoded as `0x0000....L` constants. Notable state domains:

- Link-lane electrical and protocol state: lane master selection, power states, link rates, data width, inversion, low-power detect, beacon/async TX, CDR tracking, RX termination, and RX detect.
- Power sequencing state: analog reference, VCM hold, clock enables, reset, serial/data enables, RX detect timing, voltage-boost timing, and skip-wait flags.
- Calibration and tuning state: TX/RX DCC DAC controls, VCO calibration, CDR loop controls, DPLL frequency bounds, AFE/VGA/CTLE/DFE taps, slicer levels, DAC selector controls, IQ/phase adjustment, and analog test-bus selections.
- Monitoring/debug state: LBERT mode/error fields, RX statistics counters and match patterns, OCLA enable bits, analog status, signal detect, ATB measurement controls, and reserved/debug fields.

## Dependencies

The macros depend on the include guard and generated naming conventions established earlier in the same header. They are intended to be paired with offset/address macros from sibling DPCS offset headers, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`.

External dependencies are consumers that include this header and use the constants with register access helpers. This chunk itself includes no headers and defines no helper functions. Correct behavior depends on:

- Register names matching the offset header exactly, aside from the `ix` prefix used by offset macros.
- Field masks matching their shift positions and field widths.
- Lane 2 and lane 3 replicated register layouts remaining consistent with the hardware specification.
- Reserved fields being preserved by read-modify-write users unless hardware documentation says otherwise.

## Risks

- The chunk is generated data with many repetitive names; small transcription or generator errors in one mask/shift can silently misprogram hardware.
- Cross-version headers with similar names exist nearby. Consumers must use the matching `dpcs_4_2_2_*` offset and mask headers rather than mixing 4.2.0, 4.2.3, or DCN variants.
- Several fields expose analog PHY override controls. Incorrect writes by downstream code can force resets, clocks, terminations, DACs, signal detect, or calibration paths and destabilize a lane.
- Reserved masks are exposed like normal fields. Generic write helpers that overwrite full registers risk changing reserved bits if they do not preserve previous values.
- The duplicated lane layout invites copy/paste assumptions. Lane 2 in this chunk includes far more analog and RX adaptation coverage than the lane 3 subset visible before the range ends, so consumers should not assume this chunk contains complete lane 3 coverage.

## Unresolved Cross-Chunk References

- The start boundary cuts into `DPCSSYS_CR3_LANE2_DIG_ASIC_RX_ASIC_IN_0`. Lines before 69144 contain the register comment and earlier field shifts for `RESET`, `INVERT`, `DATA_EN`, `REQ`, `LPD`, `PSTATE`, `RATE`, `WIDTH`, `RESERVED`, and `ADAPT_AFE_EN`.
- The end boundary cuts into `DPCSSYS_CR3_LANE3_DIG_RX_STAT_STAT_CTL1`. Lines after 71503 contain additional shifts and the masks for `STAT_CNT_0_EN` through `VLD_CTL`.
- Lane 3 RX power, VCO calibration, CDR, adaptation, analog override, and analog PHY definitions are only partially or not yet visible in this chunk and likely continue in later chunks.
- Runtime users of these macros are outside this range; determining exact programming sequences requires the corresponding driver source and offset definitions.
