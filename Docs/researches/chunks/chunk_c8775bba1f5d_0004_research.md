# Chunk Research: chunk_c8775bba1f5d_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 7229-9587

## Scope

This chunk is a slice of the generated AMD DPCS 4.2.0 shift/mask header. It contains only preprocessor constants for hardware register bitfields: every visible field is exposed as a `*_SHIFT` macro and a matching `*_MASK` macro. There are no functions, types, variables, conditionals, loops, inline helpers, or direct MMIO accesses in this range.

The slice contains 2,140 `#define` lines. It starts mid-register with the final mask for `DPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2`, continues through the end of lane0 TX analog field definitions, covers a large lane1 digital/analog register-field sequence, and ends mid-register at the shift definitions for `DPCSSYS_CR0_LANE1_ANA_RX_CLK_2`.

## API Surface

The API exposed by this chunk is the macro namespace used by AMDGPU display/link code and generated register access helpers to construct and decode 16-bit DPCS register values. The main convention is:

- `DPCSSYS_CR0_LANE*_...__FIELD__SHIFT` gives the field's bit offset.
- `DPCSSYS_CR0_LANE*_...__FIELD_MASK` gives the pre-shifted bit mask.
- Register blocks are identified by generated `//DPCSSYS_...` comments immediately before their fields.
- Most masks fit in `0x0000FFFFL`, showing these DPCS register fields are modeled as 16-bit register lanes inside wider C constants.

Visible macro families include:

- Tail of lane0 RX statistics: `DPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2` and `STAT_STOP` expose sample-count disable, delay-selection, and stop-control bits.
- Lane0 digital analog TX override/status fields: `DIG_ANA_TX_OVRD_OUT`, TX term-code override, term-code clock override, six TX equalization override registers, analog status, DCC DAC override registers, and `DIG_ANA_TX_OVRD_OUT_2`.
- Lane0 raw analog TX fields: `ANA_TX_OVRD_MEAS`, `ANA_TX_PWR_OVRD`, `ANA_TX_ALT_BUS`, `ANA_TX_ATB1`, `ANA_TX_ATB2`, `ANA_TX_DCC_DAC`, `ANA_TX_DCC_CTRL1`, `ANA_TX_TERM_CODE`, `ANA_TX_TERM_CODE_CTRL`, `ANA_TX_OVRD_CLK`, `ANA_TX_MISC1`, `ANA_TX_MISC2`, `ANA_TX_MISC3`, and reserved analog TX registers 2-4.
- Lane1 digital ASIC override/input/output fields: lane loopback/AC-JTAG control, TX override inputs 0-5, TX override outputs 0-1, RX override inputs 0-6, RX equalization override inputs, lane ASIC inputs, TX/RX ASIC inputs and outputs, RX CDR/VCO ASIC inputs, and OCLA clock/data enables.
- Lane1 digital TX power-control fields: TX P-states `P0`, `P0S`, `P1`, `P2`, TX power-up timing registers 0-5, DCC bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT control.
- Lane1 digital RX power/calibration fields: RX P-states `P0`, `P0S`, `P1`, `P2`, RX power-up timing registers, VCO calibration controls/timers/status, XAUI common mask, RX LBERT control/error, CDR controls/status, and DPLL frequency/bounds.
- Lane1 digital RX adaptation/statistics fields: adaptation configuration 0-9, adaptation reset, ATT/VGA/CTLE/DFE status, DFE data/error DAC offsets, slicer controls, DAC control selectors, adaptation CR bank address/data, RX statistic load/match/control/count registers, and statistic stop.
- Lane1 MPHY RX fields: PWM polarity, low-speed termination control, and analog PWM clock stable count.
- Lane1 digital analog TX/RX override fields: analog TX override/term/equalization fields, RX control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ/signal-change fields, analog status 0-1, RX term-code override, MPHY override, signal detect override, TX DCC DAC override, and TX override 2.
- Lane1 raw analog TX and start of RX fields: analog TX measurement/power/ATB/DCC/term/misc/reserved registers and the beginning of `ANA_RX_CLK_1` and `ANA_RX_CLK_2`.

## Control Flow

There is no runtime control flow. The only ordering is generated declaration order, which mirrors the hardware register layout and lane organization.

The logical progression is:

1. Finish lane0 RX statistic fields from the previous chunk.
2. Define lane0 digital analog TX control/status and raw analog TX fields.
3. Switch to lane1, beginning with digital ASIC lane/TX/RX override and actual input/output state fields.
4. Define lane1 TX and RX power-management, calibration, CDR, DPLL, adaptation, statistic, MPHY, and analog override field macros.
5. Enter lane1 raw analog TX fields and stop in the first lane1 raw analog RX clock register group.

Consumers decide all runtime behavior by combining these constants with register reads, writes, and read-modify-write helpers elsewhere. This chunk does not encode whether a field is read-only, write-only, sticky, self-clearing, or sequencing-sensitive beyond names such as `ACK`, `STATUS`, `SELF_CLEAR_DISABLE`, `OVRD_EN`, and `*_CLK`.

## State Model

This header models hardware state as compile-time constants, not as software storage.

Lane0 state visible here is concentrated around TX analog control:

- TX enable/reset/clock/data/refgen/serial state is represented by fields such as `TX_ANA_DATA_EN`, `TX_ANA_REFGEN_EN`, `TX_ANA_CLK_EN`, `TX_ANA_WORD_CLK_EN`, `TX_ANA_RESET`, `TX_ANA_SERIAL_EN`, `TX_DIV4_EN`, `TX_RXDET_EN`, and `TX_OVRD_EN`.
- TX electrical tuning is represented through term-code, driver-source, equalization pull-enable/pull-direction, pre/post cursor, EQ mux selection, DCC calibration range/control/select/clock-comparator fields, and vreg/peaking/slew/misc analog TX fields.
- TX observation and measurement use analog status, ATB selection, calibration mux/comp, VCM hold, pull-up/down, and reserved/NC fields.

Lane1 state is much broader:

- Digital ASIC override state includes request/ack handshakes, power states, rate/width, data enable, PLL selection, reset, disable, beacon, inversion, loopback, lane-master/repeater state, and cross-lane clock/shift acknowledgements.
- TX state includes P-state definitions for analog refgen, VCM hold, clocks, reset, serial enable, digital clock, data enable, RX detect permission, VBOOST allowance, and DCC calibration enable. Timing fields encode power-up delays and skip/fast controls.
- RX state includes P-state power controls, AFE/DFE/deserializer/CDR controls, RX rate/width, adaptation enables, termination, VCO calibration load values, VCO status, CDR status, DPLL frequency, and DPLL bounds.
- RX adaptation state includes configuration fields for VGA/CTLE/DFE loops, lock/hold/reset controls, DAC selector mappings, slicer levels, tap statuses, offset DACs, and error levels.
- RX statistic state includes sample-count control, pattern/mask split fields for CR1A/CR1B, statistic counter enables/count values, pause/clock/valid controls, load/start/stop controls, and calibration-comparator clock controls.
- Analog RX/TX state includes power, VCO tuning, calibration, AFE attenuation/VGA/CTLE, scope data, slicer controls, IQ phase/sense, signal change enables, term-code overrides, MPHY override, and signal detect threshold/filter/enable controls.

Several fields span multiple registers by name and must be assembled with care. Examples include lane1 `RX_REF_LD_VAL_5_0` plus `RX_REF_LD_VAL_6`, `TX_VCM_HOLD_TIME_14_0` plus `TX_VCM_HOLD_TIME_17_15`, `TX_VBOOST_DIS_TIME_12_0` plus `TX_VBOOST_DIS_TIME_13`, split CR1A/CR1B pattern and mask fields, TX equalization leg pull enable/direction fields split across `_0`-`_5`, and analog TX term code split across `term_code_reg_70` and `term_code_reg_98`.

## Dependencies

This chunk depends on the generated AMD register-header ecosystem:

- Offset/address macros for the same DPCS 4.2.0 registers must exist in companion offset headers. These shift/mask constants are useful only when paired with the correct register offsets.
- Driver code normally uses AMD register helpers/macros to apply `SHIFT` and `MASK` constants during read-modify-write operations. The constants here do not enforce mask application by themselves.
- Field names are part of the source contract for generated register tables and hand-written display PHY programming code. Renaming a macro breaks consumers even when the numeric value is unchanged.
- The lane suffix is semantically important. Lane1 macros are not interchangeable with lane0 macros unless calling code explicitly parameterizes the lane/register instance.
- The digital override fields depend on hardware handshake semantics outside this header: `REQ`, `ACK`, `VALID`, `*_OVRD_EN`, `*_SELF_CLEAR_DISABLE`, `*_START`, `*_DONE`, and clock strobe fields likely require ordered register programming by the consumer.
- Raw analog fields and digital analog override fields appear to describe related hardware signals from different control paths. For example, digital TX override fields map to analog TX clock/data/refgen/reset/serial/DCC controls also visible in raw analog TX registers.

## Risks

- The requested line range starts in the middle of `DPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2`. Only `RESERVED_15_3_MASK` is present in this chunk; the matching comment and non-reserved shift/mask definitions are in the previous chunk.
- The requested line range ends in the middle of `DPCSSYS_CR0_LANE1_ANA_RX_CLK_2`. The mask definitions for `iq_phase_adjust_reg`, `ovrd_iq_phase_adjust`, `rx_loopback_clk_reg`, `ovrd_rx_loopback_clk`, and `RESERVED_15_8` are outside this chunk.
- The generated names include reserved and `NC*` fields. These should not be treated as stable functional fields unless the hardware specification or existing driver code explicitly uses them.
- Many field groups are mechanically repeated across lanes and P-states. A lane suffix, P-state suffix, or split-field suffix error can compile cleanly while programming the wrong hardware bits.
- Some macros expose low-level PHY controls such as resets, PLL/clock enables, CDR/VCO tuning, DCC calibration, termination, signal-detect thresholds, and equalization. Incorrect sequencing or stale masks in consumers can cause link bring-up failures or unstable training without any compile-time signal.
- Handshake-like fields such as DCC DAC `REQ`/`ACK`, statistic `START`/`STOP`/`DONE`, VCO calibration enables/status, and self-clearing clock strobes require behavior from adjacent driver code. This chunk cannot prove polling, delays, or clear/write-one semantics.
- Split fields are easy to misuse because each piece has an independent mask and shift. Consumers must reconstruct the full logical value with the correct bit order and width.
- Mask constants use `L` suffixes and 16-bit-looking values. If consumers assume 32-bit field width or combine masks without narrowing to the actual register access width, reserved high bits could be mishandled elsewhere.

## Unresolved Cross-Chunk References

- Previous chunk: full definition of `DPCSSYS_CR0_LANE0_DIG_RX_STAT_STAT_CTL2`, including its comment and fields before `RESERVED_15_3_MASK`.
- Previous chunks: earlier lane0 digital ASIC, TX/RX power-control, RX calibration, RX adaptation, RX statistic, MPHY, and analog RX definitions needed to compare lane0 with the lane1 sequence in this chunk.
- Next chunk: completion of `DPCSSYS_CR0_LANE1_ANA_RX_CLK_2` masks and continuation into later lane1 analog RX registers.
- Other generated headers: companion DPCS 4.2.0 register offset headers that bind these field macros to actual register addresses.
- Driver users: source files that program DPCS lanes must be checked to resolve actual read/write direction, polling requirements, reset timing, and whether reserved/NC fields are intentionally preserved.
