# Chunk Research: chunk_a55c36e0d1da_0046

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 110448-112840

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header segment. It contains preprocessor constants only: `#define` symbols for bit shifts and masks under DisplayPort/PHY-style `DPCSSYS_CR2` lane register blocks. There are no functions, structs, enums, inline routines, runtime branches, or local storage definitions in this range.

The chunk starts inside the tail of `DPCSSYS_CR2_LANE2_DIG_ASIC_RX_CDR_VCO_ASIC_IN_1`, covers a long contiguous portion of lane 2 digital/analog TX/RX control and status masks, then enters lane 3 and stops partway through `DPCSSYS_CR2_LANE3_DIG_RX_STAT_STAT_CTL1`.

## Exported API Surface

The API surface is the macro namespace exported by this header. Each register block is introduced by a comment such as `//DPCSSYS_CR2_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0`, followed by paired field definitions:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask, usually a 16-bit `L` literal.

These definitions are intended to be paired with corresponding register offset macros, such as `ixDPCSSYS_CR2_LANE2_DIG_TX_PWRCTL_TX_PSTATE_P0`, from DCN/DPCS offset headers. Consumer code includes this header indirectly or directly from DCN 4.0.1 display components, including `dmub_dcn401.c`, `irq_service_dcn401.c`, GPIO translation/factory code, clock manager code, and resource code.

Major exported groups in this chunk:

- Lane 2 ASIC RX/TX interface controls: `DPCSSYS_CR2_LANE2_DIG_ASIC_RX_ASIC_OUT_0`, `RX_OVRD_IN_6`, `TX_OVRD_IN_5`, `TX_OVRD_OUT_1`, and `OCLA`.
- Lane 2 digital TX power control: `TX_PSTATE_P0`, `P0S`, `P1`, `P2`, TX power-up timing registers 0-5, DCC CR bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT controls.
- Lane 2 digital RX power/control/calibration/statistics: RX P-state registers, RX power-up timing registers, VCO calibration control/time/status, XAUI common mask, RX LBERT, CDR control/status, DPLL frequency/bounds, adaptation configuration/status/reset/DAC selection, CR bank access, statistic match/control/counter registers, MPHY PWM/termination controls.
- Lane 2 digital-to-analog override/status registers: TX override outputs, TX term-code override outputs, TX EQ override outputs, RX control/power/VCO override outputs, RX calibration/DAC/AFE/scope/slicer/IQ controls, analog status registers, MPHY/sigdet/DCC DAC override outputs.
- Lane 2 analog TX/RX registers: TX override measurement, power override, alternate bus, ATB registers, DCC DAC/control, term-code control, override clock, misc registers, mux selection, TX voltage regulator control/reserved registers, RX clock/CDR/slicer/power/squelch/calibration/ATB/VDAC/CDR VREG/RX VREG controls.
- Lane 3 initial digital ASIC/TX/RX controls: lane override input, TX override inputs 0-5, TX override outputs, RX override output 0, lane ASIC input, TX ASIC input/output, RX ASIC output.
- Lane 3 digital TX power/statistic controls up to the chunk boundary: TX P-state and power-up timing registers, DCC CR/DAC registers, clock alignment, TX LBERT, RX statistic load/data/match/control registers, ending after several masks for `RX_STAT_STAT_CTL1`.

## Control Flow

There is no executable control flow. The only ordering dependency is textual: consumers rely on the C preprocessor seeing these macros before later register-field helper macro expansion. Within each register block, field `SHIFT` macros are generally listed before the corresponding `MASK` macros.

The effective control behavior is imposed by register users elsewhere:

- Read/modify/write helpers use the masks to clear field bits and shifts to place encoded field values.
- Status polling code can use mask constants to isolate hardware state bits such as ACK, VALID, CDR status, sample count done, or statistic counter done bits.
- Override-enable fields control whether software-specified values replace hardware-generated lane/PHY values.

No code in this chunk validates field values against mask width. Callers must ensure values are pre-masked or fit the documented field width.

## State And Register Semantics Visible In The Chunk

The macros expose hardware state fields and writable control fields for DPCSSYS CR2 lanes 2 and 3. Visible state categories include:

- Link/lane override state: lane serial/parallel loopback, enable bits, TX request, P-state, rate, width, MPLLB selection, data enable, main/pre/post cursor settings, HDMI mode enable, clock-ready, RX detect request, inversion, low-power detect, DC coupling, FIFO, MPHY mode, reset, boost controls, transceiver mode, and DCC bypass controls.
- Handshake/status state: TX ACK, RX ACK, VALID, adaptation status, RX async data, squelch weakkeep output, TX detect result, VCO lock/load/status bits, CDR lock/status, LBERT error/status, DCC DAC ACK, and statistic completion flags.
- Power sequencing state: TX and RX P-state fields for analog reference generation, VCM hold, analog/digital clocks, reset, serial/data enable, RX detect, VBOOST, DCC compensation calibration, PWM controls, and power-up timing windows.
- Calibration and tuning state: RX VCO calibration control/time/status, DPLL frequency/bounds, CDR PI controls, adaptation ASM thresholds/timers, ATT/VGA/CTLE/DFE status fields, DFE DAC offsets, slicer controls, analog calibration DAC controls, TX/RX termination codes, TX DCC DAC selection, analog test bus controls, VDAC ranges, and voltage regulator control fields.
- Statistic collection state: RX statistic pattern masks/matches, source selectors, correlation mode, sample counters, statistic counters 0-6, pause/clock enable/valid loss controls, and stop controls.

Most masks in this chunk are 16-bit wide, matching CR-style register fields. Some names expose reserved or no-connect fields (`RESERVED_*`, `NC*`) that still occupy defined bit ranges and must be preserved by read/modify/write operations.

## Dependencies

Primary dependencies:

- The matching offset/address header for the same hardware IP generation. The symbols here identify fields but not register addresses.
- Common AMD display register access macros that expect `<register>__<field>__SHIFT` and `<register>__<field>_MASK` naming.
- Hardware documentation or generated register database that defines the semantics of each bitfield. This source appears generated and does not explain allowable encoded values.

Adjacent/generated dependencies:

- Neighboring portions of `dcn_4_1_0_sh_mask.h` define the preceding lane 2 fields before line 110448 and the remaining lane 3 fields after line 112840.
- Comparable DPCS headers, such as `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`, contain homologous symbols and can reveal generation differences or IP-version drift.

## Risks And Notes

- The chunk is generated-style data. Hand edits are high risk because a single incorrect shift or mask can corrupt hardware register programming while still compiling cleanly.
- The line range begins mid-register and ends mid-register, so chunk-local validation cannot prove complete field coverage for those two edge blocks.
- There is at least one apparent spelling anomaly preserved in macro names: `SHIFT_MASTER_LANE_ORVD_EN` appears in lane 2 `DIG_ASIC_TX_OVRD_IN_5`, matching the generated symbol spelling but likely meaning `OVRD`. Consumers must use the exact generated name.
- Several fields are named only `RESERVED`, `RESERVED_*`, or `NC*`. Callers should avoid writing meaningful values into those fields unless hardware documentation explicitly requires it.
- Some field names are lower-level analog/PHY concepts rather than display pipeline concepts. Misusing them can affect link training, PHY bring-up, power sequencing, RX detection, signal integrity, or debug paths.
- The generated literals are mostly narrow `0x....L` masks, while related IP headers sometimes use wider `0x0000....L` forms. Any comparison or generation tooling should compare numeric values, not literal formatting.
- Because there is no type safety, duplicate-looking field concepts across lanes and P-states are easy to mix. Lane 2 and lane 3 prefixes must remain intact when building register tables or macros.

## Unresolved Cross-Chunk References

- Preceding chunk needed: `DPCSSYS_CR2_LANE2_DIG_ASIC_RX_CDR_VCO_ASIC_IN_1` starts before line 110448. This chunk contains only its masks for `RX_VCO_LD_VAL` and `RESERVED_15_13`; its comment and shift definitions are immediately above this line range.
- Following chunk needed: `DPCSSYS_CR2_LANE3_DIG_RX_STAT_STAT_CTL1` continues after line 112840. This chunk includes all shifts and masks through `STAT_CNT_4_EN_MASK`; masks for `STAT_CNT_5_EN`, `STAT_CNT_6_EN`, `RESERVED_8_7`, `SC_PAUSE`, `STAT_CLK_EN`, `DATA_DLY_SEL`, `VLD_LOSS_CLR`, and `VLD_CTL` are outside the requested range.
- Whole-file merge should reconcile this chunk with neighboring lane 2/lane 3 chunks to identify repeated lane patterns, omitted lane 3 RX power/VCO/adaptation/analog sections, and whether all lane variants are generated consistently.
