# Chunk Research: chunk_a7ef082c8ac1_0004

Source path: `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj_map.h`  
Line range: 11619-15055

## Scope

This chunk is the final section of `drxj_map.h`, a generated-style register map header for the DRX39xyJ DVB frontend. It contains only C preprocessor `#define` constants and the closing `#endif`; there are no functions, structs, enums, executable statements, local comments, or includes in this line range.

The range starts inside the `SIO_PDR_MD3_CFG` pad-configuration block and continues through the remaining SIO pad/GPIO function definitions. It then covers the VSB demodulator register namespace from top-level communication and interrupt registers through VSB acquisition/tracking/equalizer/system-state controls, AGC/notch/phase-lock measurement registers, `SYSCTRL_RAM0`/`SYSCTRL_RAM1` coefficient and ratio windows, and final `VSB_TCMEQ_RAM`, `VSB_FCPRE_RAM`, and `VSB_EQTAP_RAM` memory aliases. Line 15055 is the file-level `#endif`.

## APIs And Data Surface

The exported API is macro-only. Consumers include this header to obtain register addresses (`__A`), register widths (`__W`), masks (`__M`), preset/reset-like values (`__PRE`), bit offsets (`__B`), and named field constants. The visible macro naming convention is consistent with earlier parts of the file:

- Whole-register metadata uses names such as `VSB_TOP_LOCKSTATUS__A`, `VSB_TOP_LOCKSTATUS__W`, `VSB_TOP_LOCKSTATUS__M`, and `VSB_TOP_LOCKSTATUS__PRE`.
- Field metadata uses names such as `VSB_TOP_LOCKSTATUS_LOCK__B`, `__W`, `__M`, and `__PRE`.
- Enumerated or symbolic field values appear for several controls, for example `VSB_COMM_EXEC_STOP`, `VSB_COMM_EXEC_ACTIVE`, `VSB_COMM_EXEC_HOLD`, `VSB_TOP_COMM_EXEC_*`, and `VSB_TOP_COMM_MB_MUX_OBS_*`.

Major visible macro groups:

- `SIO_PDR_*_CFG`: pad configuration for `MD3` through `MD7`, I2C SCL/SDA pins, VSYNC, SMA RX/TX, and I2S clock/data. These blocks expose `MODE`, `DRIVE`, `KEEP`, and `UIO` fields for each pad.
- `SIO_PDR_*_GPIO_FNC`: GPIO function select registers for GPIO, IRQ, MPEG transport-style pins (`MSTRT`, `MERR`, `MCLK`, `MVAL`, `MD0`-`MD7`), and SMA RX/TX, each exposing a 2-bit `SEL` field.
- `VSB_COMM_*` and `VSB_TOP_COMM_*`: execution state, mailbox, interrupt request/status/mask/stimulus, and mailbox observation/mux controls for the VSB block.
- `VSB_TOP_CKGN*`, `CYGN*`, and `SYNCCTRLWORD`: clock/carrier acquisition and tracking gains plus sync-control thresholds and enables.
- `VSB_TOP_MAINSMUP`, `EQSMUP`, `SYSMUXCTRL`, SNR thresholds, cycle/system-state observation, and small-notch control.
- `VSB_TOP_*SM*CTRL`: equalizer and system state-machine reset/training/RCA/DDM/AGC/CT control registers, with repeated fields for reset, training start, frame/cycle detection reset, DCRMV reset, equalizer-signal reset, clock freeze, bandwidth switching, and NCO timeout count enable.
- `VSB_TOP_EQCTRL`, `PREEQAGCCTRL`, `BEDETCTRL`, pre-equalizer AGC reference/ratio/truncation controls, coring selection, band-edge/carrier-frequency AGC controls, notch sweep bins/results/scales, and tap-reader controls.
- Measurement/status registers such as valid packet level, centroid delay, SNR, lock status, tap/correlation observation, current segment location, measurement period, symbol errors, error energy, slicer/BN fields, phase-lock accumulators, and DC-removal accumulators.
- `VSB_SYSCTRL_RAM0_*`: large numbered tables of FFE training/data lock ratios for RCA1/RCA2/DDM1/DDM2 and FIR train/RCA gain entries.
- `VSB_SYSCTRL_RAM1_*`: continuation of FIR RCA1 gains, RCA2 gains, DDM1/DDM2 gains, DFE lock ratios, combined DFE train/data gain fields, and final VSB RAM window aliases.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is declarative register ordering:

- The SIO section completes a pad and GPIO mux map before the VSB section begins.
- The VSB section progresses from coarse communication and interrupt control, to top-level acquisition/tracking controls, to status/measurement registers, then to RAM-backed coefficient tables.
- Repeated tables are manually expanded as numbered macros rather than represented by loops or arrays. Examples include 12-entry lock-ratio groups and 12-entry FIR gain groups.

Downstream code will impose runtime behavior by reading or writing these constants through the frontend register access layer. Typical usage is address selection via `__A`, mask/shift construction from `__M` and `__B`, and reset/default programming from `__PRE`. This header itself does not show the access functions, sequencing, polling, locking, or interrupt handling around those operations.

## State

No software state is allocated or mutated here. The macros describe hardware state in the DRX39xyJ SIO and VSB blocks:

- Pad state: per-pin mode, drive strength, keeper/pull behavior, UIO flag, and GPIO function selection for data, control, I2C, I2S, VSYNC, and SMA pins.
- VSB block lifecycle state: communication execution mode, mailbox contents, top-level execution mode, and interrupt request/status/mask/stimulus bits.
- Demodulator acquisition/tracking state: clock/carrier gain values, sync control words, SNR thresholds, state-machine update flags, state mux selection, and lock/unlock/tap-reader/segment-sync/MERSER interrupt bits.
- Equalizer and training state: equalizer state-machine reset/training/RCA/DDM controls, system state-machine reset/cycle/training/equalizer/AGC/CT controls, equalizer freeze/bypass/selection controls, pre-equalizer AGC settings, and coring/band-edge/notch controls.
- Measurement and diagnostic state: SNR, lock status, centroid delays, valid packet level, tap-read cycle, current segment location, symbol/error-energy counters, BN/slicer thresholds, phase/clock accumulators, and DC-removal accumulators.
- Coefficient and adaptation state: SYSCTRL RAM entries for FFE/DFE lock ratios and FIR training/data gains, including RCA1/RCA2/DDM1/DDM2 train and data variants.
- Memory window state: TCMEQ, FCPRE, and EQTAP RAM address aliases with exposed RAM word fields.

## Dependencies

This chunk depends on the surrounding `drxj_map.h` namespace for the beginning of the file, include guard, and preceding register-map families. The opening line range is not self-contained because it starts after the beginning of `SIO_PDR_MD3_CFG`; `SIO_PDR_MD3_CFG__A`, `__W`, `__M`, `__PRE`, and `MODE` field metadata are above line 11619.

The macros are intended to be consumed by driver code elsewhere in `drivers/media/dvb-frontends/drx39xyj/`, likely through generic register read/write helpers that understand the `__A`, `__W`, `__M`, `__B`, and `__PRE` convention. This chunk does not define those helpers and does not indicate whether a field is read-only, write-only, write-one-to-clear, latched, volatile, or timing-sensitive.

The VSB names imply dependence on ATSC/VSB demodulator concepts and hardware micro-architecture: state machines, carrier/clock tracking, AGC, equalization, notch detection, trellis/TCM equalizer RAM, feed-forward/feed-back equalizer taps, and training/data lock ratios. The file provides bit layout, but not the higher-level algorithms or valid programming sequences.

## Risks

- The chunk begins mid-register at `SIO_PDR_MD3_CFG_DRIVE__M`; processing this range in isolation can miss the address and upper metadata for `SIO_PDR_MD3_CFG`.
- Register-map macros are densely mechanical. Any accidental edit to an address, mask, width, bit offset, or preset value can silently program the wrong hardware field.
- Many repeated names differ only by number or by train/data/RCA/DDM suffix, for example `FFERCA1TRAINLKRATIO1` through `12`, `FFERCA1DATALKRATIO1` through `12`, `FIRDDM1GAIN*`, and `FIRDDM2GAIN*`. Copy/paste or code-generation drift is a high risk.
- Some field groups carry hardware sequencing implications not expressed in the header, especially resets, `STARTTRN`, freeze/bandwidth switches, NCO timeout counters, interrupt status/mask/stimulus fields, and mailbox execution controls.
- `__PRE` values are presented as constants but the chunk does not prove whether they are reset defaults, recommended initialization values, or generated presets; consumers must avoid assuming semantics beyond local driver convention.
- RAM windows at the end expose raw 12-bit or 16-bit word fields. Incorrect indexing or width handling in consumer code can corrupt equalizer/filter coefficient memory rather than a single scalar register.

## Unresolved Cross-Chunk References

- Lines before 11619 contain the start of `SIO_PDR_MD3_CFG` and all earlier SIO definitions. The full pad-map sequence and include guard cannot be reconstructed from this chunk alone.
- No lines follow this chunk; line 15055 closes the header with `#endif`. Therefore later VSB definitions are not missing, but higher-level user code remains outside this source file.
- Register access helpers, lock/polling behavior, and initialization sequences are unresolved because this header only defines constants.
- The exact meaning of enumerated values and preset values requires either the hardware documentation or driver code that applies these macros.
- Active use versus dead/generated-only definitions cannot be determined from the chunk. Cross-referencing consumer C files is needed to identify which SIO pins, VSB interrupts, state controls, and RAM tables are actually programmed.
