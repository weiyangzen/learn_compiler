# Chunk Research: chunk_15bdc54eb043_0002

Source: `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj_map.h`
Line range: 3810-7750

## Scope

This chunk is part of the generated DRXJ register map header. It contains preprocessor constants only: register addresses (`__A`), field widths (`__W`), field masks (`__M`), power-on/default values (`__PRE`), bit offsets (`__B`), and enumerated values for hardware and firmware-visible state. There are no C functions, structs, or executable branches in this line range.

The first line, `ORX_FWP_IQM_FRQ_W__PRE`, is the tail of an `ORX_FWP` register definition that begins before this chunk. The last line, `SCU_RAM_ORX_MER_MIN_DB__A`, starts a `SCU_RAM_ORX` register definition that continues after this chunk.

## API Surface

The API exported by this chunk is a large set of C macros used by the DRXJ driver to address hardware registers through the DAP/FASI access helpers included by `drxj.c`.

Major macro families in this range:

- `ORX_EQU_*` at `0x2030000+`: OOB equalizer control, mailbox, interrupt state/mask/sticky-mask, feed-forward and feedback filter coefficients, equalizer error/MER registers, and sync length.
- `ORX_DDC_*` at `0x2040000+`: OOB digital down-converter control, mailbox, interrupt registers, quadrant decode mapping, differential/coherent decode selection, and output frequency offset settings.
- `ORX_CON_*` at `0x2050000+`: OOB carrier/timing/control-loop registers, reset bits, carrier phase/frequency/amplitude readbacks, loop gains, amplitude/phase thresholds, wave-lock controls, and timing-loop settings.
- `ORX_NSU_*` at `0x2060000+`: OOB analog/front-end namespace for standby controls, LO frequency/mode/power, saw/pre-saw threshold, tuner RF/IF/BPF gain words, and noise-shaper bit swaps.
- `ORX_TST_*` at `0x23f0000+`: OOB test block execution and AOX test register.
- `QAM_COMM_*`, `QAM_TOP_*`, `QAM_FQ_*`, `QAM_SL_*`, `QAM_DQ_*`, `QAM_LC_*`, `QAM_VD_*`, `QAM_SY_*`: QAM demodulator common control, annex/constellation selection, feed-forward equalizer, slicer, decision-feedback equalizer, loop controller, Viterbi decoder, and sync block registers.
- `QAM_VD_ISS_RAM__A`, `QAM_VD_QSS_RAM__A`, `QAM_VD_SYM_RAM__A`: base addresses for QAM Viterbi-related RAM windows.
- `SCU_COMM_*`, `SCU_TOP_*`, `SCU_LOW_RAM__A`, `SCU_HIGH_RAM__A`: system-control-unit execution/state registers and RAM base markers.
- `SCU_RAM_AGC_*`, `SCU_RAM_FEC_*`, `SCU_RAM_GPIO__A`, `SCU_RAM_INHIBIT_*`, `SCU_RAM_HTOL_*`, `SCU_RAM_TR_*`, `SCU_RAM_ATV_*`, `SCU_RAM_ORX_*`: SCU high-RAM firmware variables for AGC, FEC counters, GPIO/debug transport buffers, ATV measurement/control values, and beginning of OOB runtime state.

The header-wide optional `_REGISTERTABLE_` section is outside this chunk, but these macros participate in the same generated map contract. Consumers generally use the `__A` symbols with `drxj_dap_read_reg16`, `drxj_dap_write_reg16`, `drxdap_fasi_write_reg32`, or `drxdap_fasi_write_block`.

## Register Families And State

### ORX Equalizer

`ORX_EQU_COMM_EXEC` exposes the standard generated execution state values `STOP`, `ACTIVE`, and `HOLD`. The mailbox register has control/observe bits plus 3-bit control and observe mux selectors. Interrupt status, mask, and sticky-mask bits distinguish feed-forward-filter read and feedback-filter read events.

The equalizer coefficient area defines:

- Feed-forward filter controls: scale, LMS update enable, step size, leakage, rewrite control, and complex coefficients `C0` through `C10`.
- Feedback filter controls: LMS update enable, step size, leakage, rewrite control, and complex coefficients `C0` through `C5`.
- Coefficients are 12-bit real/imaginary fields. `ORX_EQU_FFF_C4RE_RW__PRE` defaults to `0x400`, making it the centered/default tap while most neighboring taps default to zero.
- Error source selection switches between CMA and DDA error, and test input selection switches between CMA and DDA signal inputs.
- Read-only error/MER-like state includes `EDI`, `EDQ`, `ECI`, `ECQ`, and `MER`.

### ORX DDC, Carrier, NSU, Test

`ORX_DDC_DEC_MAP_W` maps four quadrants and has a differential-decoding bit. `ORX_DDC_OFO_SET_W` packs phase, CRX high-time, inversion, and disable bits into one 16-bit word. The driver later resets this register to `ORX_DDC_OFO_SET_W__PRE` during OOB setup.

`ORX_CON_RST_W` exposes individual reset bits for carrier phase (`CPH`), timing (`CTI`), negative/positive kernel paths (`KRN`/`KRP`). The surrounding carrier loop registers carry phase, frequency, amplitude readbacks and tuning constants. These are low-level loop-control surfaces; incorrect masks or defaults would affect OOB acquisition and tracking.

`ORX_NSU_AOX_STDBY_W` is an 8-bit power/standby bitmap for ADC, AMP, BIAS, PLL, PD, TAGC IF/RF, and filter. The generated enum names encode two silicon profiles (`A1` and `A2`) where "on" and "off" sometimes map in opposite semantic directions. The driver uses the `A2_ON` constants as a grouped power-control mask.

### QAM Common, Top, Equalizers, Slicer

`QAM_COMM_INT_REQ` exposes request bits for QAM slicer (`SL`), loop controller (`LC`), Viterbi decoder (`VD`), and sync (`SY`) subblocks. `QAM_TOP_ANNEX` enumerates annex A/B/C/D and `QAM_TOP_CONSTELLATION` enumerates none, QPSK, and QAM8 through QAM256.

`QAM_FQ_*` defines the feed-forward equalizer. Its mode register contains tap reset, tap LMS update, and tap drain bits. It also exposes MU/LA factors, center-tap index/value, and a 24-complex-tap table (`EL0` through `EL23`, real/imaginary, 12-bit). The generated defaults place the center tap at index `0x13` with value `0x600`.

`QAM_SL_*` defines slicer control and status: mailbox muxing, interrupts for median error and MER, slicer mode selection for LC/DQ/VD, rotation disables, DFE disable, radius mix, tilt compensation, K factor, median filter parameters, alpha, phase limit, MTA length, median error, and error power.

`QAM_DQ_*` defines the decision-feedback equalizer. Its mode bits mirror reset/LMS/drain control and add a feedback mode selector with CMA, radius, DFB, and trellis modes. It has CMA ratio presets for QPSK/QAM16/QAM64/QAM256/QAM1024, quality weighting controls/functions, raw-error state, and a 28-complex-tap table (`EL0` through `EL27`, real/imaginary, 12-bit).

### QAM Loop Controller, Viterbi, Sync

`QAM_LC_*` defines loop controller mailbox and interrupts (`READY`, `OVERFLOW`, `FREQ_WRAP`), enable bits, loop coefficients (`CA`, `CF`, `CF1`, `CP`, `CI`, `EP`, `EI`), quality lookup table entries, equalizer timing offset, LPF factors, rate/frequency/symbol-frequency controls, MTA length, amplitude/radius/phase registers, and related limits. The driver writes many of these during QAM tuning and recovery.

`QAM_VD_*` defines Viterbi decoder state: status, unlock, min/max thresholds, traceback value, measurement period/prescale, delta path metric, quadrature-symbol and symbol error counters with fixed mantissa/exponent fields, and relock count.

`QAM_SY_*` defines QAM sync state: lock/unlock/timeout/control-word interrupt bits, sync status, timeout, low/acquire/high watermarks, unlock flag, and control word. The driver adjusts `QAM_SY_TIMEOUT` and sync watermarks during QAM setup and resume paths.

### SCU And Firmware RAM

`SCU_COMM_EXEC` and `SCU_TOP_COMM_EXEC` follow the same `STOP`/`ACTIVE`/`HOLD` convention as other blocks. `SCU_TOP_MWAIT_CTR` controls memory-wait selection and NMI/ready behavior. `SCU_LOW_RAM__A` and `SCU_HIGH_RAM__A` are base markers for firmware-visible RAM windows.

The `SCU_RAM_AGC_*` area from `0x831e96` through `0x831ec3` holds AGC state and tuning variables:

- RF max, fast control delays, KI counters/cycle lengths, RF sense deviation min/max.
- `SCU_RAM_AGC_KI` packs digital gain, RF gain, IF gain, IF AGC disable, IF polarity inversion, and RF polarity inversion.
- `SCU_RAM_AGC_KI_RED` packs inner/RF/IF reduction values.
- Min/max gain thresholds, clip/sense sums, clip/sense cycle counters, direction timeouts/windows/steps.
- Input gain current/target/min/max and IF/RF accumulator high/low words.

`SCU_RAM_FEC_*` exposes firmware counters for measurement count, accumulated corrected codewords, accumulated uncorrected codewords, accumulated error bits, packet failures, and GPIO. The corrected codeword low/high pair is used as a 32-bit value by driver code.

`SCU_RAM_TR_SHORT_BUF_*` and `SCU_RAM_TR_LONG_BUF_*` are contiguous 16-bit debug/transport buffers. `SCU_RAM_ATV_*` defines analog TV measurement values and AGC/backporch parameters. The visible `SCU_RAM_ORX_*` entries define OOB firmware runtime state for RF RX frequency value, data-rate enumeration, SCU lock state, lock bitmap, target mode, and the start of MER minimum dB.

## Control Flow

This chunk has no executable control flow. It encodes hardware and firmware state machines as constants:

- All `*_COMM_EXEC` registers use the generated three-state convention: `STOP`, `ACTIVE`, and `HOLD`.
- Mailbox registers expose control/observe bits and mux selections used to steer observation/control paths.
- Interrupt groups follow a common pattern of request/status/mask/sticky-mask registers.
- QAM equalizer mode bits (`TAPRESET`, `TAPLMS`, `TAPDRAIN`) and ORX equalizer update bits trigger hardware-side transitions.
- SCU RAM values are firmware-owned state variables. Driver control flow writes them before issuing SCU commands or starting demodulator modes.

Observed driver usage in `drxj.c`:

- `drxj.c` includes this header and uses the macros as register addresses and bit masks.
- AGC setup writes many `SCU_RAM_AGC_*` variables and modifies `SCU_RAM_AGC_KI`/`SCU_RAM_AGC_KI_RED` fields with masks and shifts.
- FEC counters from this chunk are reset and read through both 16-bit and 32-bit register helpers.
- QAM setup uses `QAM_TOP_ANNEX_*`, QAM equalizer/loop/sync registers, `QAM_DQ_QUAL_FUN0__A` block writes, and `QAM_VD_*` measurement/error registers.
- OOB setup uses `ORX_NSU_AOX_STDBY_W`, `ORX_DDC_OFO_SET_W`, `ORX_NSU_AOX_LOPOW_W`, `SCU_RAM_ORX_RF_RX_DATA_RATE_*`, and `SCU_RAM_ORX_TARGET_MODE_*`.
- SCU firmware startup/stop paths write `SCU_COMM_EXEC__A` with `SCU_COMM_EXEC_ACTIVE` or `SCU_COMM_EXEC_STOP`.

## Dependencies

Compile-time dependencies:

- The file is a generated header guarded by `__DRXJ_MAP__H__`.
- Under `_REGISTERTABLE_`, the complete header depends on `registertable.h` and declares `drxj_map` tables. That conditional section is outside this chunk but applies to this generated map as a whole.

Runtime dependencies:

- These definitions are meaningful only with the DRXJ DAP/FASI bus access layer used by `drxj.c`.
- Address constants and bit layouts must match the firmware/register map generated from `reg_map` in 2010.
- Several SCU RAM symbols in this chunk are consumed together with command/parameter/result macros located later in `drxj_map.h`.
- OOB `SCU_RAM_ORX_*` state in this chunk depends on additional `SCU_RAM_ORX_*` thresholds and gain-correction constants defined after line 7750.

## Risks

- Generated-file drift: hand-editing any address, mask, width, or default can silently break hardware access. The header explicitly states it was generated and should not be changed.
- Packed bitfield risk: many driver writes use read/modify/write with masks and shifts. A wrong `__B` or `__M` value would corrupt neighboring hardware state, especially in `SCU_RAM_AGC_KI`, `SCU_RAM_AGC_KI_RED`, `ORX_DDC_OFO_SET_W`, and QAM mode registers.
- Width/sign risk: several registers are 8-, 9-, 11-, 12-, 14-, or 15-bit values carried in 16-bit access helpers. Driver code also writes negative values cast to `u16` for some OOB thresholds outside this exact slice; consumers must know which fields are signed firmware quantities despite unsigned masks.
- Contiguous-table risk: QAM tap arrays and SCU debug buffers are represented as individually named addresses but are used like contiguous memory regions in driver loops and block writes. Any skipped address or wrong stride would affect all following tap/buffer access.
- Split 32-bit counter risk: `SCU_RAM_FEC_ACCUM_CW_CORRECTED_LO__A` and the following high word are used as a 32-bit counter. Endianness, alignment, and low-address selection matter when using `drxdap_fasi_write_reg32`.
- Silicon-profile naming risk: `ORX_NSU_AOX_STDBY_W_*_A1_*` and `*_A2_*` constants can map opposite semantics onto the same bit value. Driver code must choose the correct profile constants.
- Boundary risk: this chunk starts and ends mid-register-family, so a per-file summary must merge it with adjacent chunks before treating the `ORX_FWP` and `SCU_RAM_ORX` groups as complete.

## Unresolved Cross-Chunk References

- `ORX_FWP_IQM_FRQ_W__PRE` at line 3810 belongs to an `ORX_FWP` definition whose address/width/mask and related fields are defined before this chunk.
- The final visible macro, `SCU_RAM_ORX_MER_MIN_DB__A`, lacks its width/mask/default in this chunk; those are expected immediately after line 7750.
- Additional `SCU_RAM_ORX_*` constants used by OOB setup in `drxj.c`, such as frequency gain correction and lock thresholds, are outside this range.
- SCU command and parameter/result mailboxes (`SCU_RAM_COMMAND__A`, `SCU_RAM_PARAM_*__A`, command enum values) are outside this range but interact with the SCU execution and RAM variables defined here.
- `SCU_RAM_QAM_*` firmware RAM variables used heavily by QAM setup in `drxj.c` are outside this range, while hardware-side QAM LC/DQ/FQ/SY/VD registers are inside it.
- Earlier header constants such as `DRXJ_QAM_SL_SIG_POWER_*` are outside this chunk but are used with QAM slicer/error-power calculations that read registers defined here.
