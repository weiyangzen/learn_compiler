# Chunk Research: chunk_95b73ee57a5b_0001

Source path: `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj_map.h`

Line range: 1-3809

## Scope

This chunk is the opening 3,809 lines of a generated DRXJ hardware register map header. It contains copyright and generation metadata, the include guard, optional register-table declarations, and preprocessor constants for the first major DRXJ register banks. There are no C functions, structs, enums, loops, or runtime branches in this slice; its API surface is the collection of exported `#define` symbols consumed by driver code.

The visible macro families are:

- `ATV_*`: analog television communication, top-level control, carrier recovery, output, standby, and AFT registers.
- `AUD_*`: audio subsystem communication, audio top tracing, demodulator controls/status, DSP controls/status, and DSP memory windows.
- `FEC_*`: forward-error-correction top, deinterleaver, Reed-Solomon, output controller, and RAM base registers.
- `IQM_*`: IQ measurement/control blocks for frequency/clock rate, rotator, channel filter, analog front-end, and coefficient/rotator RAM.
- `ORX_*`: start of OOB receiver communication/top/front-end preprocessing registers, ending mid-register at `ORX_FWP_IQM_FRQ_W`.

## Exported API

The header exposes register metadata through a generated naming convention:

- `<REG>__A`: hardware address.
- `<REG>__W`: register or field width in bits.
- `<REG>__M`: bit mask.
- `<REG>__PRE`: preset/reset/default value.
- `<REG>_<FIELD>__B`, `__W`, `__M`, `__PRE`: bit offset, width, mask, and preset for subfields.
- `<REG>_<ENUM>` or `<REG>_<FIELD>_<ENUM>`: named legal or conventional values for fields.

When `_REGISTERTABLE_` is defined, the chunk includes `<registertable.h>` and declares external `drxj_map[]` and `drxj_map_info[]`. In the normal driver build, the public interface is macro-only.

Important visible register banks:

- `ATV_COMM_*` and `ATV_TOP_COMM_*` define common execution state (`STOP`, `ACTIVE`, `HOLD`), mailbox fields, interrupt request/status/mask/set-mask fields, and key constants such as `0xFABA`.
- `ATV_TOP_*` defines analog-video parameters: carrier recovery thresholds and loop coefficients, equalizer coefficients, rotation mode, modulation control, standard/polarity, video amplitude/peak, SIF gain, DAC/output formatting, standby, and override/SFR controls.
- `AUD_COMM_*`, `AUD_TOP_*`, `AUD_DEM_*`, and `AUD_DSP_*` define audio start/stop controls, observation muxes, trace FIFO registers, audio standard selection/result constants, demodulator status bits, RDS data/count fields, FM/NICAM/BTSC thresholds, I2S configuration, automatic volume control, audio matrixing, beeper, AV sync, firmware revision reads, and DSP memory base windows.
- `FEC_COMM_*`, `FEC_DI_*`, `FEC_RS_*`, and `FEC_OC_*` define common FEC execution and interrupt routing plus deinterleaver, Reed-Solomon metrics, output-controller synchronization, rate-control, FIFO, packet interface, OCR capture, and RAM base addresses.
- `IQM_COMM_*`, `IQM_FS_*`, `IQM_FD_*`, `IQM_RC_*`, `IQM_RT_*`, `IQM_CF_*`, and `IQM_AF_*` define IQM execution, rate/offset registers, QAM/VSB adjustment selectors, rotator settings, channel-filter taps and power measurement, analog front-end monitoring, ADC format, clipping/sense controls, AGC reads, PGA/reference settings, standby bits, and test/amux registers.
- `ORX_COMM_*`, `ORX_TOP_*`, and the start of `ORX_FWP_*` define OOB receiver execution, interrupt routing, top mode/rate selection, ADC interface formatting, FWP mailbox/mux fields, AAG length/threshold/counts, PFI coefficient presets, KR1 read/threshold, DGN mantissa/exp fields, and Nyquist coefficient addressing.

## Control Flow

This chunk has no executable control flow. It supports control flow in consumers by providing constants that driver routines pass into low-level register access helpers.

Visible control-state patterns:

- Most major blocks define `COMM_EXEC` values for `STOP`, `ACTIVE`, and sometimes `HOLD`. Consumers can transition hardware blocks by writing these values to the `__A` address.
- Many blocks expose `COMM_MB` control and observe bits plus mux selectors, giving consumers a consistent mailbox/observation model.
- Interrupt handling is represented as parallel `INT_REQ`, `INT_STA`, `INT_MSK`, and `INT_STM` registers. The naming suggests request, status, mask, and set-mask/state-mask paths rather than a C interrupt flow inside this file.
- FEC subblocks model event flow through status/mask bits for deinterleaver status/timeout, Reed-Solomon failure/measurement, and output-controller lock/lost/FIFO/OCR/status-change events.
- IQM and ORX blocks mirror the same top-level execution pattern, so runtime sequencing in `drxj.c` can stop lower blocks, program rate/filter/front-end registers, then reactivate the block.

## State Model

The state represented here is hardware state, not C object state.

- Reset or recommended defaults are encoded by `__PRE` macros. Examples include analog ATV defaults, FEC measurement periods and rate-control values, IQM filter/rotator defaults, and ORX mode/filter defaults.
- Bit masks and widths are the authority for valid writes and reads. Some registers use 1-bit control flags, while others expose packed mantissa/exponent formats, 10/12/15/16-bit counters, or split high/low rate words.
- Several status registers expose readback state: audio carrier/NICAM/stereo/RDS status, FEC lock/failure/measurement counters, IQM analog-front-end monitors and AGC values, and ORX AAG counters/KR1 amplitude.
- Some macros define semantic value sets that correspond to higher-level driver concepts, such as audio standards, AV sync mode, I2S polarity/word length, FEC annex, QAM/VSB adjustment selection, transport interface inversion, and OOB data rates.
- The file itself does not enforce field composition. Consumers must combine values and masks correctly before writing registers.

## Dependencies

Direct dependencies visible in this chunk:

- The include guard is `__DRXJ_MAP__H__`.
- Optional `_REGISTERTABLE_` builds depend on `<registertable.h>` and external definitions of `register_table_t`, `register_table_info_t`, `drxj_map`, and `drxj_map_info`.

Observed repository consumers:

- `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj.c` includes this header and uses these macros with DAP/FASI access helpers such as register reads/writes and block writes.
- `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj.h` stores shadows for some ATV top registers, including equalizer coefficients and analog-video thresholds.
- `sources/linux/drivers/media/dvb-frontends/drx39xyj/drx_driver.h` defines higher-level audio/FEC configuration enums whose values are mapped to the hardware constants from this header by implementation code.

## Risks

- This is generated code marked "DO NOT CHANGE"; manual edits risk diverging from the hardware register source and from any register-table generation flow.
- Macro values are untyped and globally visible. Incorrect value composition, missing masks, or writing an enum value intended for one field into another field can compile cleanly while programming hardware incorrectly.
- Width and mask metadata are easy to misuse with multiword registers. Several rates/counters are split into low/high registers, and consumers must use the correct 16-bit or 32-bit access helper.
- Some fields use inverted or revision-specific semantics. Examples in this chunk include A1/A2 standby values with opposite active/standby encodings and audio status bits where a set bit can mean "not detected" or "bad".
- Duplicate addresses appear for different semantic views, such as NICAM additional bits/CIB at the same address. This can be intentional aliasing but is risky for generic register-table tooling or naive deduplication.
- The chunk includes memory/RAM base addresses without size metadata (`FEC_*_RAM__A`, `AUD_*_DRAM/PRAM`, `IQM_RT_RAM__A`). Block writes need bounds from other sources.
- Because this file contains hardware ABI constants, any truncation or regeneration mismatch would affect runtime tuning, lock detection, BER reporting, and analog/OOB setup.

## Unresolved Cross-Chunk References

- The chunk ends at line 3809 after `ORX_FWP_IQM_FRQ_W__M`; `ORX_FWP_IQM_FRQ_W__PRE` is on the next line outside this chunk. The complete register metadata for `ORX_FWP_IQM_FRQ_W` must be completed by the following chunk.
- ORX processing continues after this slice with `ORX_EQU_*` and likely later OOB receiver blocks. This report only covers `ORX_COMM`, `ORX_TOP`, and the beginning of `ORX_FWP`.
- Later source chunks likely define QAM, VSB, SCU RAM, and additional ORX register banks referenced by `drxj.c`; whole-file analysis must merge those banks with the ATV/AUD/FEC/IQM/partial-ORX coverage here.
- Register-table definitions for `_REGISTERTABLE_` are only declared here. Their storage and any generated metadata arrays are outside this chunk or outside this header.
