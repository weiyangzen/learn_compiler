# Research: sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj_map.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj_map.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj_map.h/chunk-6badc514631b-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj_map.h/chunk-6badc514631b-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj_map.h/chunk-6badc514631b-00003-of-00004_research.md` |
| 4 | 786432-1013732 | `Docs/researches/chunks/sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj_map.h/chunk-6badc514631b-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6badc514631b-00001-of-00004`

## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj_map.h`

Generated C header for the DRX39xyJ DVB frontend register map. It contains only preprocessor constants: register addresses (`__A`), bit widths (`__W`), masks (`__M`), reset/preset values (`__PRE`), bit offsets (`__B`), and named field values. The banner says it was generated from `reg_map` by `IDF:x 1.3.0` on 2010-01-18 and should not be edited manually.

Important visible configuration is organized by hardware blocks: `ATV_*` analog video/top controls, `AUD_*` audio demod/DSP/XFP/XDFP memory and I2S controls, `FEC_*` forward error correction blocks, `IQM_*` IQ mixer/filter/AGC blocks, and `ORX_*` receiver/front-end processing blocks. Common patterns include `*_COMM_EXEC` run-state values such as `STOP`, `ACTIVE`, `HOLD`; `*_COMM_MB` control/observe mux fields; interrupt request/status/mask/sticky-mask groups; and per-block tuning registers for thresholds, gains, rates, filters, sync, FIFO, RAM, and firmware revision reads.

The only conditional dependency visible is `_REGISTERTABLE_`: if defined, the header includes `<registertable.h>` and declares external `register_table_t drxj_map[]` and `register_table_info_t drxj_map_info[]`. Otherwise it is a standalone macro map guarded by `__DRXJ_MAP__H__`.

Integration role: driver code can use these constants to perform low-level register reads/writes without hard-coded numeric addresses. The naming scheme encodes register hierarchy and field layout, enabling call sites to compose masked writes and decode status registers consistently across analog TV, audio, FEC, IQM, and ORX hardware subsystems.

Risks: because this is generated hardware ABI/source-of-truth data, manual edits can silently break device programming. Many values are already shifted masks or shifted enum values, so consumers must not shift them twice. Some field names use inverted or hardware-specific semantics, for example “not detected” status bits and A1/A2 active/standby values with opposite encodings. The chunk is incomplete and ends mid-definition at `ORX_FWP_IQM_FRQ_W__W`, so no conclusions should be drawn about the remainder of the file.

Study notes: read constants by suffix first: `__A` address, `__B` bit position, `__W` width, `__M` mask, `__PRE` reset/default. Treat named enum values as register-ready values unless surrounding driver helpers prove otherwise. Pay special attention to repeated interrupt triplets (`INT_STA`, `INT_MSK`, `INT_STM`) and duplicated address aliases such as visible NICAM-related reads at `0x1020038`, which may represent alternative interpretations of the same hardware register.

### Chunk 2: `chunk-6badc514631b-00002-of-00004`

## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj_map.h`

This chunk is a generated-style hardware register map for the `drx39xyj` DVB frontend driver. It contains only preprocessor constants, not executable logic. The symbols encode register addresses, bit widths, bit masks, reset/preset values, bit offsets, and named enum-like field values for multiple demodulator/control blocks.

Important naming pattern:

- `*_A`: register or RAM address.
- `*_W`: field width in bits.
- `*_M`: mask value.
- `*_PRE`: preset/default value.
- `*__B`: bit offset for subfields.
- Plain suffix values such as `*_STOP`, `*_ACTIVE`, `*_QAM64`, `*_ENABLE`: symbolic field values already shifted/masked for direct register composition.

Major visible blocks:

- `ORX_EQU_*`: equalizer control, interrupts, feed-forward/filter coefficients, feedback filter coefficients, error/MER reporting, and sync length.
- `ORX_DDC_*`: digital down-converter control, differential decoding/map settings, offset/phase control.
- `ORX_CON_*`: control-loop parameters for carrier phase, timing, kernel/reset bits, loop gains, delays, and thresholds.
- `ORX_NSU_*`: analog/tuner-side standby, LO frequency/mode/power, RF/IF/BPF gain, and bit-swap controls.
- `QAM_*`: QAM demodulator subsystem, including top-level annex/constellation selection, equalizer tap RAM/registers, slicer, decision quality, lock carrier, Viterbi decoder, and sync control.
- `SCU_*`: system/control-unit state, low/high RAM bases, AGC/FEC/ATV/ORX shared RAM locations and state values.

Integration role: this header is likely consumed by register read/write helper code elsewhere in the driver. The constants provide the ABI between driver software and demodulator firmware/hardware register layout. The register address spaces are clearly segmented, e.g. `ORX_*` around `0x2030000`-`0x23F0010`, `QAM_*` around `0x1400000`-`0x14A0000`, and `SCU_*` around `0x800000`/`0x831E96+`.

Dependencies are implicit: code using this file must know how to apply masks and shifted values correctly, and how to access the device register/RAM address space. The chunk itself has no includes, types, functions, structs, or build conditionals visible.

Risks and caveats:

- This is a partial chunk: it begins mid-symbol near `RX_FWP_IQM_FRQ_W__M` and ends with a truncated `SCU_RAM_ORX_TARGET_MOD...`, so file guards, comments, generation provenance, and surrounding definitions are unavailable.
- Many values are hardware-sensitive magic constants. Incorrect edits can silently break tuning, lock acquisition, AGC, equalization, or firmware communication.
- Some named values share numeric encodings depending on silicon variant or mode, e.g. several `A1_*` and `A2_*` standby meanings under `ORX_NSU_AOX_STDBY_W_*`.
- Several repeated tap tables are contiguous and patterned; off-by-one address or preset changes would be easy to miss in review.
- Masks appear to be field-positioned in some cases, not raw unshifted masks, so consumers must not blindly shift already shifted symbolic values.

Study notes:

- Treat this as a register specification, not business logic.
- When tracing behavior, search for specific `*_A` or symbolic values in driver code to find actual access paths.
- For QAM behavior, start with `QAM_TOP_ANNEX`, `QAM_TOP_CONSTELLATION`, `QAM_LC_*`, `QAM_DQ_*`, `QAM_VD_*`, and `QAM_SY_*`.
- For ORX behavior, focus on `ORX_EQU_*`, `ORX_DDC_*`, `ORX_CON_*`, and `SCU_RAM_ORX_*` state/lock symbols.
- For AGC/FEC status, the `SCU_RAM_AGC_*` and `SCU_RAM_FEC_*` addresses are the visible RAM-backed interface points.

### Chunk 3: `chunk-6badc514631b-00003-of-00004`

## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj_map.h`

This chunk is a generated-style hardware register map for the DRX39xyJ DVB frontend driver. It contains only C preprocessor constants, no functions or data objects. The macros describe register/RAM addresses, field widths, masks, reset/default values, and enumerated values for SCU RAM demodulator control plus several SIO hardware blocks.

Important symbol pattern:
- `*_A`: register or RAM address, e.g. `SCU_RAM_COMMAND__A 0x831FFD`.
- `*_W`: field width in bits.
- `*_M`: bit mask.
- `*_PRE`: reset/default/preset value.
- Nested field macros add `__B` for bit offset and repeat width/mask/preset.
- Enumerated value macros encode legal symbolic values for fields.

Major visible areas:
- `SCU_RAM_ORX_*`: OOB receiver tuning/status parameters, including RF/IF gain, AGC/DGN loops, frequency/phase/timing/equalizer lock thresholds, reset controls, and bitrate-related values such as `SCU_RAM_ORX_FREQ_GAIN_CORR_1544KBPS`, `2048KBPS`, `3088KBPS`.
- `SCU_RAM_ATV_*`: analog TV standard/detection/AGC controls. Visible standards include `MN`, `B`, `G`, `DK`, `L`, `LP`, `I`, and `FM`. AGC mode fields include video AGC velocity, BPC enable, SIF AGC standard, fast VAGC enable, and modulation workaround bypass.
- `SCU_RAM_QAM_*`: QAM demodulator environment, FSM, lock, events, equalizer, and active-parameter state. It defines annex values `A` through `D`, constellations `QAM_16` through `QAM_256`, interleave modes, symbol-rate high/low words, FSM states, lock flags, event bits, CMA radii, and control enables.
- `SCU_RAM_VSB_*`: VSB control/status region with AGC/monitor mode, notch threshold, AGC power target, field/segment numbers, and reserved slots.
- `SCU_RAM_PARAM_*`, `SCU_RAM_COMMAND`, `SCU_RAM_VERSION_*`: command mailbox ABI for firmware-like demod operations. Commands include reset, set environment, set/get parameter, start/hold/resume/stop, QAM IRQ/task/FSM operations, debug/admin commands, and an auxiliary atomic-access command. Result constants include `OK`, `UNKCMD`, `UNKSTD`, `INVPAR`, and `SIZE`.
- `SIO_COMM_*`, `SIO_TOP_*`, `SIO_HI_RA_RAM_*`, `SIO_HI_IF_*`, `SIO_CC_*`, `SIO_SA_*`, `SIO_PDR_*`: serial I/O, top-level communication, register-access RAM, debug/interface, clock control, serial audio or sideband access, and pad/pin drive configuration blocks.

Dependencies and integration role are implicit: this header is meant to be included by driver code that performs register reads/writes through helper routines elsewhere. The driver likely passes these addresses, masks, and field constants into generic bitfield accessors. This chunk does not show those helpers, so the actual access semantics, endianness handling, locking, and I/O transport are unavailable here.

ABI/binary-tooling relevance is high. The constants encode the hardware/firmware ABI: command IDs, status values, mailbox parameters, interrupt/event bits, version nibbles, PLL modes, pad config fields, and register addresses. Any renumbering or mask change would alter device behavior even though the C compiler sees only macros.

Risks:
- Several logical namespaces reuse numeric command values, e.g. QAM IRQ commands and debug commands both define `0x80`-range values under `SCU_RAM_COMMAND`; callers must combine them with the correct standard/context.
- Many fields are narrower than their containing word; writes must preserve unrelated bits using masks rather than blasting full 16-bit registers.
- Reserved registers and `RSV` fields are visible throughout; writing them without vendor guidance could destabilize hardware.
- Some masks encode shifted values, such as lock states using `0x4000`, `0x8000`, `0xC000`; callers must not treat all enum values as unshifted raw field values.
- The chunk begins and ends mid-file, so include guards, generation comments, surrounding register ranges, and any local conventions are not visible.

Study notes:
- Treat this as a register database, not algorithmic code.
- Learn the naming convention first; it is the key to reading call sites.
- For command flow, focus on `SCU_RAM_PARAM_0..15`, `SCU_RAM_COMMAND`, and result/lock constants.
- For demod lock/debug behavior, focus on `SCU_RAM_QAM_LOCKED`, `SCU_RAM_QAM_FSM_STATE*`, `SCU_RAM_QAM_FSM_LOCK_FLAGS`, and QAM event occurrence registers.
- For board bring-up or transport issues, focus on `SIO_COMM_*`, `SIO_HI_RA_RAM_*`, `SIO_CC_*`, and `SIO_PDR_*` because they describe communication, register access, clocking, and pad configuration.

### Chunk 4: `chunk-6badc514631b-00004-of-00004`

## `sources/bpf-next/drivers/media/dvb-frontends/drx39xyj/drxj_map.h`

This chunk is a hardware register map header for the DRX39xyJ DVB frontend. It contains only preprocessor constants: register addresses, field widths, masks, reset/preset values, bit offsets, and some enumerated field values. No functions, types, includes, or executable logic are visible.

Important macro convention visible throughout:

- `FOO__A`: register address.
- `FOO__W`: register or field width in bits.
- `FOO__M`: mask, usually already positioned for the field.
- `FOO__PRE`: preset/reset/default value, also often already positioned.
- `FOO_FIELD__B`: bit offset for a subfield.
- Nested constants such as `VSB_COMM_EXEC_ACTIVE` or `VSB_TOP_COMM_MB_CTL_CTL_ON` are legal encoded values for fields.

The first visible block defines `SIO_PDR_*` pad/pin configuration registers around `0x7F002F`-`0x7F005F`. These cover media data pins `MD4`-`MD7`, I2C pins, VSYNC, SMA RX/TX, I2S clock/data, and GPIO function-select registers. The pad config fields are repetitive: `MODE`, `DRIVE`, `KEEP`, and `UIO` within 9-bit registers. Function-select registers are 2-bit selectors.

The main body defines VSB demodulator control/status registers:

- `VSB_COMM_*` and `VSB_TOP_COMM_*`: execution state, mailbox, interrupt request/status/mask/sticky-mask controls.
- `VSB_TOP_*`: acquisition/tracking gains, sync controls, system mux controls, SNR thresholds, lock status, equalizer state-machine controls, AGC controls, notch detection/sweep controls, phase-lock controls, and measurement/error counters.
- `VSB_SYSCTRL_RAM0_*` and `VSB_SYSCTRL_RAM1_*`: dense RAM-mapped parameter tables for FFE/DFE training and data lock ratios plus FIR gain pairs.
- `VSB_TCMEQ_RAM__A`, `VSB_FCPRE_RAM__A`, `VSB_EQTAP_RAM__A`: base addresses for RAM windows, with visible field definitions for 16-bit or 12-bit RAM entries.

Dependencies are implicit: this header is meant to be consumed by driver register access helpers elsewhere. The constants form the hardware ABI between the Linux frontend driver and the demodulator firmware/register interface. Code using these macros must apply the masks and preset values consistently; the header itself provides no type checking or access abstraction.

Risks and gotchas:

- This appears generated or mechanically derived; copy/paste drift would be hard to detect by review alone.
- Field masks and preset values are already shifted in many cases, so callers must not assume raw unshifted field values.
- Register widths vary from 1 to 16 bits while constants are plain integer macros.
- The chunk starts mid-file and ends at `#endif`, so include guards, license text, earlier register blocks, and helper conventions are not visible.
- Visible address gaps, such as around the SIO block, should be treated as hardware layout details or unavailable context, not errors from this chunk alone.

Study notes: read this file as a symbolic register database, not hand-written logic. The useful mental model is “block prefix + address space + field suffix.” For example, `VSB_TOP_LOCKSTATUS_*` reports lock-related state bits, while `VSB_TOP_EQSM*CTRL_*` encodes different equalizer state-machine control presets.
