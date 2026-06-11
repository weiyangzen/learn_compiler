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
