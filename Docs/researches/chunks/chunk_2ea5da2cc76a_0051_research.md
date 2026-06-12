# Chunk Research: chunk_2ea5da2cc76a_0051

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 122581-124984

## Scope

This chunk is a generated-style AMD DCN 4.1.0 ASIC register bitfield header. It exposes preprocessor constants, not functions or executable logic. The visible API is a set of `#define` symbols named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The line window contains 2,404 source lines, including 2,169 macro definitions and 235 register-section comments. All visible masks are 16-bit register-field masks with `L` suffixes. Fields are primarily under `DPCSSYS_CR2_LANEX_*` and `DPCSSYS_CR2_RAWLANEX_*`, covering DisplayPort/PHY lane control, RX/TX power sequencing, analog override, PCS crossbar, and lane FSM status/control.

## API Surface

The macros form a register-field API for low-level AMD display/PHY code that needs to construct, mask, or decode register values. Consumers are expected to combine a field value shifted by `__SHIFT` with the matching `_MASK`, or to mask-and-shift a readback value.

Major register groups visible in this chunk:

- `DPCSSYS_CR2_LANEX_DIG_ASIC_*`: ASIC-facing RX/TX handshake and override fields. The chunk starts mid-register for `DPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_OUT`, then defines RX input fields such as `RESET`, `INVERT`, `DATA_EN`, `REQ`, `LPD`, `PSTATE`, `RATE`, `WIDTH`, `ADAPT_AFE_EN`, `ADAPT_DFE_EN`, and `CDR_TRACK_EN`. It also exposes RX EQ, CDR/VCO load values, RX ACK/VALID/adaptation status, TX override routing, and OCLA enable bits.
- `DPCSSYS_CR2_LANEX_DIG_TX_PWRCTL_*`: TX power-state and timing fields for `P0`, `P0S`, `P1`, and `P2`, plus TX power-up timers and TX DCC DAC bank/control/address/ack registers. Common power-state fields include analog refgen, VCM hold, analog clock, word clock, reset, serial enable, digital clock, data enable, RX detect, and DCC compensation calibration enable. `P2` additionally exposes `TX_P2_ALLOW_VBOOST`.
- `DPCSSYS_CR2_LANEX_DIG_RX_PWRCTL_*`: RX power-state fields for `P0`, `P0S`, `P1`, and `P2`, with AFE enable, clock regulator enable, clock enable, deserializer enable, CDR enable, VCO frequency/calibration resets, continuous calibration enable, and digital clock enable. RX power-up timing registers cover AFE enable timing, clock timing, CDR timing, and related waits.
- `DPCSSYS_CR2_LANEX_DIG_RX_VCOCAL_*` and `DPCSSYS_CR2_LANEX_DIG_RX_CDR_*`: VCO calibration control/status and CDR control/status fields, including frequency tune/load, calibration requests, calibration done/status bits, PI/phase-related control, DPLL frequency, and frequency bounds.
- `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_*`: RX adaptation configuration/status. This includes adaptation timing/config registers `ADPT_CFG_0` through `ADPT_CFG_9`, CTLE/VGA/ATT/DFE enable and threshold fields, DFE tap mu/thresholds, reset controls, status readback for ATT/VGA/CTLE/DFE tap codes, slicer controls, VDAC offsets, DAC control selection, and CR bank address/data fields.
- `DPCSSYS_CR2_LANEX_DIG_RX_STAT_*`: RX statistics/pattern matching controls and counters. Visible fields include sample count load/start/stop, data mask, pattern A/B masks and values, correlation/stat source selection, counter enables, clock enable, valid-loss clear/control, seven `STAT_CNT_*` registers, and calibration compare-clock control.
- `DPCSSYS_CR2_LANEX_DIG_MPHY_*`: MPHY RX PWM, LS termination, and PWM clock stable count control fields.
- `DPCSSYS_CR2_LANEX_DIG_ANA_*`: Digital-to-analog override output definitions. These cover TX analog override, TX termination code and clock override, TX EQ override pieces, RX control/power/VCO/calibration/DAC/slicer/IQ override fields, analog status, MPHY override, signal-detect override, TX DCC DAC override, and secondary TX override fields.
- `DPCSSYS_CR2_LANEX_ANA_*`: Direct analog lane fields for TX and RX. TX groups include override measurement, power override, alternate bus, ATB measurement selection, DCC DAC/control, termination code/control, override clock, misc registers, mux selection, VREG control, and reserved registers. RX groups include clocking, CDR/deserializer, slicer control, power control, signal detect, calibration, ATB/regref/measurement, VDAC range, CDR VREG, and VREG control.
- `DPCSSYS_CR2_RAWLANEX_DIG_PCS_XF_*`: Raw-lane PCS crossbar TX/RX input, override, output, adaptation, lane-number, ATE, termination, EQ override, phase calibration, and status fields. These mirror or bypass lane control signals such as reset, request, PSTATE, LPD, width, rate, MPLL selection/enable, DETRX request/result, RX data enable, adaptation request/continuous/off-cancel, VCO/ref load overrides, and TX/RX termination controls.
- `DPCSSYS_CR2_RAWLANEX_DIG_FSM_*`: Raw-lane FSM override and status fields. This includes FSM jump address/enables, command start, override enable, break, memory address monitor, FSM state/status bits, and many one-bit fast-path enable/status registers for RX startup, RX adapt/calibration, AFE/DFE, bypass, ref-level, IQ, supervisor, TX common mode/RX detect, RX power-up, VCO wait/calibration, CMN calibration MPLL status, and continuous RX calibration/adaptation/data/phase flows.

## Control Flow

There is no executable control flow in this chunk. The closest visible control-flow representation is encoded as hardware-control bitfields:

- Request/acknowledge handshakes: fields such as `REQ`, `ACK`, `VALID`, `DETRX_REQ`, `DETRX_RESULT`, `ADAPT_REQ`, `PH2_CAL_REQ_VAL`, and `PH2_CAL_ACK_VAL` describe hardware state-machine synchronization points.
- Override enable/value pairs: many registers follow a `*_OVRD_VAL` plus `*_OVRD_EN` pattern. Software control flow outside this header likely writes the value field first and asserts the enable field to bypass normal hardware sequencing.
- FSM override controls: `FSM_JMP_ADDR`, `FSM_JMP_EN`, `FSM_CMD_START`, `FSM_OVRD_EN`, and `FSM_BREAK` indicate an externally controlled lane FSM path, but the actual sequencing logic is not present in this header.
- Fast-path one-bit controls/statuses: `FAST_RX_*`, `FAST_TX_*`, and `FAST_SUP` fields look like compact knobs or status flags for calibration/power-up microsequences, but this chunk only names their bit positions.

## State Exposed

This chunk exposes the following hardware state categories:

- Lane protocol and link state: `PSTATE`, `LPD`, `RATE`, `WIDTH`, `RESET`, `REQ`, `ACK`, `VALID`, `DATA_EN`, `INVERT`, `DISABLE`, `ALIGN_EN`, and lane master/other-lane synchronization fields.
- TX power and analog state: TX analog refgen, VCM hold, clock enables, reset, serial/data enable, RX detect permission, vboost permission, DCC compensation calibration, TX termination, TX EQ pre/post/main-style controls, drive source, data rate, div4, MPLL clock enables, and override enables.
- RX power and analog state: AFE/clock/CDR/deserializer enables, VCO frequency/calibration reset, continuous calibration, RX data rate, RX DFE/adaptation enables, slicer controls, CDR/VCO tuning, signal detect, RX termination, RX scope/calibration muxes, DAC controls, and VREG/ATB measurement fields.
- Equalization/adaptation state: CTLE, VGA, attenuation, DFE tap thresholds, mu settings, saturation counters, adaptation reset bits, adaptation status codes, DFE tap readback, and IQ adjustment controls.
- CDR/VCO/DPLL state: CDR tracking, CDR SSC, VCO low-frequency flags, reference/VCO load values, VCO calibration controls, DPLL frequency and bounds, and CDR status/readback fields.
- Test/diagnostic state: LBERT TX/RX mode and error fields, RX statistics and pattern matching counters, ATE override fields, OCLA RX dword clock/data enable, analog ATB measurement fields, and FSM monitors.
- Reserved/NC state: many registers expose `RESERVED_*` or `NC*` masks. These are part of the register layout but should not be treated as functional API unless another source defines their semantics.

## Dependencies

This header chunk has no local includes, types, functions, or data definitions. Its dependencies are implicit:

- C preprocessor availability for macro expansion.
- Register address definitions in companion headers, likely the corresponding DCN 4.1.0 offset/header files, because this chunk only defines field shifts and masks.
- Register access helpers elsewhere in the AMD DRM display driver that know how to apply `*_SHIFT` and `*_MASK` constants to hardware reads/writes.
- Hardware/firmware documentation for the semantic meaning and legal values of multi-bit fields such as `PSTATE`, `RATE`, `WIDTH`, `TX_ANA_DATA_RATE`, `CTLE_*`, `DFE_*`, `VCO_*`, `MPLL*`, `FSM_STATE`, and the many calibration timing/count fields.

## Risks

- Partial chunk boundaries: the chunk begins inside `DPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_OUT`, so its first visible lines lack the register comment and the `TX_ACK__SHIFT` definition likely appears in the previous chunk. The chunk also ends at the comment for `DPCSSYS_CR2_RAWLANEX_DIG_FSM_FAST_RX_CONT_AFE_CAL`, before that register's field definitions.
- Reserved-bit misuse: many masks cover `RESERVED_*` and `NC*` regions. Code that blindly writes full 16-bit values could alter reserved hardware state unless it preserves or masks those bits according to the hardware programming guide.
- Value width assumptions: multi-bit fields vary widely in width, including split logical values such as `TX_VCM_HOLD_TIME_14_0` plus `TX_VCM_HOLD_TIME_17_15`, or TX EQ controls split across multiple registers. Consumers must not infer width solely from field names.
- Handshake ordering risk: request/ack/status fields are visible, but ordering, polling, timeout, and clear semantics are not represented here. Incorrect sequencing in consumers can cause stuck lane state machines or missed status transitions.
- Override enable/value pairing risk: numerous fields expose both override value and override enable bits. Enabling an override with stale value bits, or clearing an override without restoring normal hardware sequencing, can affect link training, calibration, power, or signal integrity.
- Generated-header drift: this file likely mirrors ASIC register metadata. Manual edits or cross-version reuse of similarly named masks from another DCN revision would be high risk.
- Naming inconsistencies: this chunk includes spellings such as `SHIFT_MASTER_LANE_ORVD_EN` and `SQ_CTRL_TRESH_REG`. These may be generated names and should not be "corrected" in consumers without checking all references.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR2_LANEX_DIG_ASIC_TX_ASIC_OUT`: only trailing fields are visible at lines 122581-122585. The preceding field definitions and section comment are outside this chunk.
- `DPCSSYS_CR2_RAWLANEX_DIG_FSM_FAST_RX_CONT_AFE_CAL`: only the section comment appears at line 124984. Its `__SHIFT` and `_MASK` definitions are outside this chunk.
- Register addresses are not present in this `_sh_mask.h` chunk. Any code-level mapping from these masks to MMIO offsets must be resolved in adjacent generated register headers.
- Semantic enum values for multi-bit fields are not present. The chunk defines locations and masks only, not legal values, reset values, read/write permissions, or side effects.
- Control logic that uses the handshakes, power-state fields, calibration fields, and FSM controls is outside this header and must be researched in the AMD DCN driver source that includes this file.
