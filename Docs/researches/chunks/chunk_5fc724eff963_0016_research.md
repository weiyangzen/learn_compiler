# Chunk Research: chunk_5fc724eff963_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`  
Line range: 36584-39011

## Scope

This chunk is a generated AMD DPCS 3.1.4 shift/mask header slice. It contains only C preprocessor field macros for `DPCSSYS_CR2` lane registers: `<register>__<field>__SHIFT` constants and `<register>__<field>_MASK` constants. There are no functions, structs, enums, conditionals, register offsets, or executable statements in this range.

The range starts mid-register in lane 1, at the tail of `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_1`, and then covers the remainder of lane 1 field definitions through analog RX ATB measurement reserved fields. It switches to lane 2 at line 37584 and covers lane 2 digital ASIC override/status fields, TX/RX power and calibration fields, RX adaptation/statistics fields, MPHY RX fields, and the beginning of analog TX override/EQ fields. The range ends at `DPCSSYS_CR2_LANE2_DIG_ANA_TX_EQ_OVRD_OUT_3`; subsequent lane 2 analog TX/RX field definitions are outside this chunk.

Within the requested lines there are 2,155 `#define` lines, 273 generated register comment markers, and 268 unique register macro prefixes visible.

## APIs And Exports

The exported API surface is macro-only:

- `DPCSSYS_CR2_LANE{1,2}_...__FIELD__SHIFT` gives the bit index for a field within a 16-bit DPCS register.
- `DPCSSYS_CR2_LANE{1,2}_...__FIELD_MASK` gives the already-positioned field mask, usually with an `L` integer suffix.
- `//DPCSSYS_...` comments group the generated field macros by hardware register but do not compile into symbols.

Major visible export groups:

- Lines 36584-36654: lane 1 RX VCO calibration controls, timing, and status fields, including continuous calibration enable, calibration reset/status, DPLL calibration gain, VCO counter/frequency tune, and calibration done/up/correct indicators. The first visible register is partial.
- Lines 36655-36746: lane 1 RX alignment, LBERT, CDR, DPLL frequency, and DPLL frequency-bound fields.
- Lines 36747-37120: lane 1 RX adaptation controller and statistics fields: adaptation timing/configuration, CTLE/DFE/slicer override/status fields, adaptation reset, DAC control selection, CR bank address/data, match controls, statistic counter enables, sample counters, counter results, and stop/control fields.
- Lines 37121-37583: lane 1 MPHY RX and analog TX/RX field masks: PWM/termination/stable-clock fields, TX analog override, termination, EQ, RX control/power/VCO/calibration/DAC/AFE/scope/slicer/phase/status/sigdet fields, TX DCC fields, and several analog-only reserved measurement fields.
- Lines 37584-38045: lane 2 digital ASIC override and ASIC-observed fields for lane loopback, TX override inputs/outputs, RX override inputs/outputs, EQ override inputs, CDR/VCO ASIC inputs, OCLA control, and additional TX/RX override groups.
- Lines 38046-38230: lane 2 TX power state, power-up timing, DCC CR bank/DAC control, TX clock align, and TX LBERT fields.
- Lines 38231-38545: lane 2 RX power state, RX power-up timing, VCO calibration controls/timing/status, RX alignment, LBERT, CDR, and DPLL fields.
- Lines 38546-38936: lane 2 RX adaptation, statistic, and MPHY RX fields. These mirror the lane 1 adaptation/statistics field layout with `LANE2` prefixes.
- Lines 38937-39011: lane 2 analog TX override, termination, termination clock, and EQ override fields through `DIG_ANA_TX_EQ_OVRD_OUT_3`.

## Control Flow

There is no runtime control flow in this chunk. The file is declarative generated metadata:

1. A comment names a DPCS hardware register.
2. One or more `__SHIFT` macros define field bit positions.
3. Matching `_MASK` macros define the same fields as positioned masks.
4. The generated order follows the hardware register map and repeats similar lane-local blocks for lane 1 and lane 2.

Runtime behavior is entirely external. Driver code includes this header, combines these field macros with the matching DPCS 3.1.4 register-offset header, and performs MMIO or indirect register operations through AMDGPU/DC register helpers.

## State Model

These macros describe hardware-visible register fields rather than software-owned state.

The lane 1 portion models receive-side clock/data recovery and calibration state, adaptation state, statistic collection, analog override state, and analog status fields. Important state domains include RX VCO calibration sequencing, DPLL frequency bounds, CDR gain/phase controls, AFE/DFE/CTLE adaptation configuration and status, statistic-match/count windows, MPHY RX low-speed/PWM controls, TX/RX analog override enables and values, signal-detect override outputs, and TX DCC DAC controls.

The lane 2 portion starts earlier in the lane lifecycle than the lane 1 portion in this chunk. It includes digital ASIC override inputs and observed ASIC inputs/outputs, TX and RX power-state definitions (`P0`, `P0S`, `P1`, `P2`), power-up timing, TX DCC DAC control, lane-2 VCO calibration, CDR/DPLL, RX adaptation/statistics, MPHY RX controls, and initial analog TX override/EQ fields.

Several fields are explicit control bits or enables (`*_OVRD_EN`, `*_RESET`, `*_RST`, `*_EN`, `SKIP_*`, `START_*`, `STAT_CNT_*_EN`). Others expose readback/status bits (`*_STATUS`, `*_DONE`, `*_ACK`, `*_ASIC_IN`, `*_ASIC_OUT`, `*_STAT`, `*_CORRECT`, `*_UP`). The header does not indicate access permissions, reset values, latch behavior, or whether status bits are clear-on-read/write-one-to-clear.

## Dependencies

This chunk has no local include dependencies inside the requested line range. Its practical dependencies are external:

- The file prologue and include guard earlier in `dpcs_3_1_4_sh_mask.h`.
- The matching DPCS 3.1.4 offset/address header, which supplies register addresses for these shift/mask field definitions.
- AMDGPU/DC register helpers that know how to apply field masks and shifts to hardware register reads/writes.
- Hardware-generated register metadata for DPCS 3.1.4, which is the source of truth for lane numbering, reserved fields, field widths, and repeated lane layouts.
- Neighboring lane chunks and sibling ASIC revision headers for confirming whether lane 1 and lane 2 field layouts intentionally match other lanes or have per-lane differences.

## Risks And Fragility

- Boundary incompleteness: line 36584 starts after the first three shift definitions for `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_1`, and the grouping comment for that register is outside the chunk.
- Boundary incompleteness at the end: line 39011 finishes `LANE2_DIG_ANA_TX_EQ_OVRD_OUT_3`, but `OUT_4`, `OUT_5`, and subsequent lane 2 analog RX definitions continue after the requested range.
- The lane 1 and lane 2 blocks are highly repetitive. A copy/paste or scripted substitution error can silently address the wrong lane because many field names and masks are otherwise identical except for `LANE1` versus `LANE2`.
- Many registers expose override bits and enable gates. Setting value fields without the corresponding `*_OVRD_EN`, `EN`, or load/clock bit may have no effect; setting enable/reset/skip fields at the wrong time may disrupt PHY calibration or link training.
- Reserved fields are explicitly generated with masks. Consumers should not treat these masks as safe writable fields; reserved-bit preservation likely depends on read-modify-write behavior outside this header.
- Some logical values are split across multiple registers, such as analog TX EQ pull/pre/post controls and VCO calibration/status fields. Consumers must preserve ordering and combine fields consistently across those registers.
- Banked/indexed paths are visible (`CR_BANK_ADDR`/`CR_BANK_DATA`, DCC CR bank fields). Correct access sequencing is not encoded by these macros.
- Statistic and sample-count registers include done bits and multiple counter enables. The header does not document whether counters are synchronous, latched, self-clearing, or need a stop/pause sequence before reading.
- All masks are literal constants, mostly 16-bit. Incorrect type promotion or use with helpers expecting unshifted masks could produce bad writes; callers must use the AMD field-helper convention expected by this generated header.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `DPCSSYS_CR2_LANE1_DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_1`, including its comment and shift definitions for bits 0-2, is outside this range.
- Previous chunk: earlier lane 1 DPCS blocks and any lane 0 definitions are not visible here, so full cross-lane symmetry cannot be verified from this chunk alone.
- Next chunk: lane 2 analog TX EQ `OUT_4`/`OUT_5` and analog RX override/control/status fields continue after line 39011.
- Companion offset header: the register addresses corresponding to these field macros are not present in this `*_sh_mask.h` slice.
- Driver call sites: the exact AMDGPU/DC code paths that program DPCS CR2 lane 1 and lane 2 registers, including required sequencing around resets, calibration, power states, and statistics reads, are not visible in this chunk.
- Hardware documentation: reset values, legal enum meanings, read/write permissions, side effects, and timing requirements for calibration, power-state, override, and statistic fields must be resolved outside this generated header.
