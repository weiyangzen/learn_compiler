# Chunk Research: chunk_2c92cb820f6f_0002

Source path: `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj.c`
Line range: 8992-12391

## Scope

This chunk covers the final portion of the Micronas DRX39xxJ DVB frontend driver. It starts at the `rw_error` tail of `qam64auto()` from the previous chunk, then defines the QAM256 auto-lock helper, QAM channel selection, QAM/8VSB statistics paths, ATV and OOB shutdown/setup helpers, channel/standard/power controls, device open/close, firmware upload/verify, LNA GPIO handling, and the Linux DVB frontend callbacks/registration surface.

The chunk ends at module metadata for `drx39xxj_attach()` and `drx39xxj_ops`. It is not self-contained because many low-level register helpers, data structures, constants, and standard-specific setup helpers are defined earlier in the same source file or in included driver headers.

## APIs And Entry Points

- `qam256auto(demod, channel, tuner_freq_offset, lock_status)` polls QAM lock state, checks QAM MER/CNR, and optionally mirrors the spectrum for QAM256 auto-acquisition.
- `set_qam_channel(demod, channel, tuner_freq_offset)` validates requested QAM constellation/standard, programs QAM, and performs auto acquisition for Annex B or Annex C.
- `get_qamrs_err_count(dev_addr, rs_errors)` reads Reed-Solomon and SNC failure counters from QAM/FEC registers into `struct drxjrs_errors`.
- `get_sig_strength(demod, sig_strength)` maps IF/RF AGC register values to a relative 0-100 signal-strength value.
- `ctrl_get_qam_sig_quality(demod)` computes QAM MER/CNR, pre/post bit errors, bit counts, and block errors, then accumulates them in DVBv5 stats.
- `power_down_atv(demod, standard, primary)` stops ATV demod/audio and the relevant IQM blocks.
- `power_down_aud(demod)` stops the audio block and clears `ext_attr->aud_data.audio_is_active`.
- `set_orx_nsu_aox(demod, active)` changes OOB analog/NSU/AOX standby bits.
- `ctrl_set_oob(demod, oob_param)` either powers off OOB when `oob_param == NULL`, or programs an OOB downstream channel, filters, lock thresholds, pads, and starts OOB SCU operation.
- `ctrl_set_channel(demod, channel)` is the central channel-programming routine after the standard has been selected.
- `ctrl_sig_quality(demod, lock_status)` refreshes DVB statistics for VSB or QAM.
- `ctrl_lock_status(demod, lock_stat)` sends an SCU GET_LOCK command and maps firmware lock result words to `enum drx_lock_status`.
- `ctrl_set_standard(demod, standard)` powers down the previous demodulation mode, records the new standard, and performs minimal standard-specific preparation.
- `drxj_reset_mode(ext_attr)` initializes cached AGC, pre-SAW, and PGA configuration defaults based on LNA presence.
- `ctrl_power_mode(demod, mode)` drives device power-up/down sequencing and standard shutdown before low-power modes.
- `ctrl_set_cfg_pre_saw(demod, pre_saw)` and `ctrl_set_cfg_afe_gain(demod, afe_gain)` update cached and, when active, hardware pre-SAW/PGA settings.
- `drxj_open(demod)` initializes the chip, uploads/verifies firmware, resets driver state, writes version information, disables OOB/audio/LNA, and marks the demod open.
- `drxj_close(demod)` powers the device down and clears opened state.
- `drx_u_code_compute_crc()`, `drx_check_firmware()`, and `drx_ctrl_u_code()` implement firmware CRC, metadata scan, upload, and readback verification.
- `drxj_set_lna_state(demod, state)` uses UIO1 as a read/write GPIO to enable/disable the LNA.
- DVB frontend callbacks exposed through `drx39xxj_ops` include init, sleep, set frontend, read status, read BER, read strength, read SNR, read uncorrected blocks, I2C gate control, set LNA, tune settings, and release.
- `drx39xxj_attach(i2c)` is the exported symbol. It allocates driver state, clones default attribute templates, opens the device, initializes stats metadata, and returns `struct dvb_frontend *`.

## Control Flow

The QAM acquisition path begins when `ctrl_set_channel()` dispatches Annex A/B/C standards to `set_qam_channel()`. Explicit QAM64/QAM256 is only accepted for Annex B in this chunk; QAM16/32/128 are rejected there. The helper sets `ext_attr->constellation` and mirror state, calls `set_qam()`, then waits through `qam64auto()` or `qam256auto()`. The range only contains the full QAM256 loop; it repeatedly calls `ctrl_lock_status()`, uses `ctrl_get_qam_sig_quality()` to check CNR above 26.8 dB, extends its timeout after demod lock, and flips spectrum through `qam_flip_spec()` if FEC lock does not follow and channel mirror is auto.

For `DRX_CONSTELLATION_AUTO`, Annex B first tries QAM256, and if full lock is not reached it switches to QAM64. Before the QAM64 retry, it reads `SCU_RAM_QAM_CTL_ENA__A`, clears the acquisition-enable bit, forces the QAM FSM target to rate hunting, calls `set_qam(..., QAM_SET_OP_CONSTELLATION)`, restores the original control word, and then runs `qam64auto()`. Annex C auto mode only tries QAM64 with the same acquisition-disable/rate-hunting transition. On errors after auto mutation, `channel->constellation` is restored to `DRX_CONSTELLATION_AUTO`.

Statistics update is split by standard. `ctrl_sig_quality()` always tries to refresh relative strength through `get_sig_strength()`. For 8VSB, no-lock states mark all bit/block/CNR stats unavailable; lock states call VSB helpers for post-RS packet errors, pre/post Viterbi BER counters, and MER. For QAM standards, `ctrl_get_qam_sig_quality()` reads QAM RS counters, QAM slicer error power, SNC failure period, and Viterbi quadrature symbol errors. It derives MER via `log1_times100()`, derives Viterbi SER and RS counters from exponent/mantissa fields, updates DVBv5 stat scales, and accumulates counters into `dtv_property_cache`.

Standard and power control are layered. `ctrl_set_standard()` powers down the previous standard (`power_down_qam()` or `power_down_vsb()`), records the new standard, then performs a QAM firmware-version read or VSB leakage/gain setup. `ctrl_power_mode()` wakes the device first if necessary, resets cached AFE defaults on full power-up, or shuts down the active standard/audio/ATV path before writing `SIO_CC_PWD_MODE__A` and `SIO_CC_UPDATE__A`. Before deeper sleep modes, it reinitializes HI, sets the sleep bit in `ext_attr->hi_cfg_ctrl`, and sends `hi_cfg_command()`.

OOB setup has a long register-programming sequence. Passing `NULL` stops OOB via an SCU DEMOD_STOP command, powers down analog OOB blocks, stops `ORX_COMM_EXEC`, clears `ext_attr->oob_power_on`, and returns. Passing a real `struct drxoob` validates 70-130 MHz input in KHz, transforms frequency into an internal unit, interpolates the tracking filter config from `ext_attr->oob_trk_filter_cfg`, stops/resets OOB, sends SET_ENV with data-rate/spectrum/frequency/filter parameters, programs OOB pad drive, AGC thresholds, DDC, lock thresholds, PFI and Nyquist coefficients, starts ORX and SCU, enables OOB analog blocks, writes pre-SAW threshold, and marks OOB powered.

The Linux DVB callback flow is: `drx39xxj_attach()` allocates state and calls `drxj_open()` immediately. Later, `drx39xxj_set_frontend()` powers up, optionally opens the I2C gate for tuner programming, records tuner IF in KHz, maps `SYS_ATSC` to 8VSB or `SYS_DVBC_ANNEX_B` to Annex B QAM, calls `ctrl_set_standard()`, fills a default `struct drx_channel`, calls `ctrl_set_channel()`, then disables LNA. `drx39xxj_read_status()` calls `ctrl_lock_status()`, maps DRX lock states to Linux `FE_HAS_*` flags, and refreshes quality stats.

Firmware control is invoked from `drxj_open()`. The open routine powers up, discovers capabilities, soft-resets clock domains, disables analog/OOB/audio/MPEG outputs, stops SCU, temporarily marks the instance opened so firmware upload helpers can run, calls `drx_ctrl_u_code(..., UCODE_UPLOAD)`, optionally verifies with `UCODE_VERIFY`, then starts SCU, initializes scan parameters, default modes, smart antenna, driver version registers, OOB-off state, audio defaults, and LNA-off state. `drx_ctrl_u_code()` requests firmware from the kernel firmware API, checks magic/count, optionally scans aux version blocks, checks per-block CRC when enabled, writes each block through `drxdap_fasi_write_block()`, or verifies by chunked `drxdap_fasi_read_block()` plus `memcmp()`.

## State And Data Effects

- `demod->my_ext_attr` (`struct drxj_data`) is the main mutable state. This chunk reads and writes `standard`, `constellation`, `mirror`, `oob_power_on`, `aud_data.audio_is_active`, OOB filter/gain fields, AGC/PGA/pre-SAW caches, `reset_pkt_err_acc`, `hi_cfg_ctrl`, and `has_lna`.
- `demod->my_common_attr` stores power/open/firmware state. This chunk updates `current_power_mode`, `is_opened`, scan timeout/desired lock, microcode file/verification paths via attach defaults, and `intermediate_freq` after tuner IF discovery.
- `state->frontend.dtv_property_cache` accumulates DVBv5 statistics. Strength is stored as relative 0-65535. CNR uses `FE_SCALE_DECIBEL` and a signed value scaled by 1000 for QAM and by 100 for VSB helper output. Pre/post bit errors and counts plus block errors/counts are counter scales when available.
- The input `struct drx_channel` can be mutated. Auto QAM changes `channel->constellation` to QAM256 or QAM64 during acquisition and restores `AUTO` on successful return or on `rw_error` if `auto_flag` is set. Bandwidth can also be normalized or derived from symbol rate in `ctrl_set_channel()`.
- Hardware state is changed extensively through DAP/FASI register reads/writes and SCU commands. Effects include QAM FSM control, AGC/PGA/SAW configuration, IQM/ATV/AUD/ORX/SCU `COMM_EXEC` state, power-management level, pad drive settings, OOB filters, OOB lock thresholds, firmware memory contents, and LNA GPIO output.
- `drx39xxj_state` holds the I2C adapter, demod pointer, `frontend`, and `i2c_gate_open`. The gate state is changed only after `ctrl_i2c_bridge()` succeeds.
- `drx39xxj_attach()` allocates all owning objects and initializes stat lengths/scales. `drx39xxj_release()` closes hardware unless removed, then frees `my_ext_attr`, `my_common_attr`, `my_i2c_dev_addr`, `demod`, and `state`.

## Dependencies

- Low-level I/O helpers are outside this chunk: `drxj_dap_read_reg16()`, `drxj_dap_write_reg16()`, `drxdap_fasi_write_block()`, `drxdap_fasi_read_block()`, `scu_command()`, `hi_cfg_command()`, and `init_hi()`.
- Standard-specific helpers outside this range include `set_qam()`, `qam64auto()`, `qam_flip_spec()`, `set_vsb()`, `set_vsb_leak_n_gain()`, `power_down_qam()`, `power_down_vsb()`, `set_iqm_af()`, and VSB metric helpers.
- DVB/kernel APIs include `struct dvb_frontend`, `struct dtv_frontend_properties`, `request_firmware()`, `release_firmware()`, `kmemdup()`, `kfree()`, `memcpy()`, `memcmp()`, `jiffies`, `jiffies_to_msecs()`, `msleep()`, `do_div()`, and frontend/tuner ops.
- Firmware format dependencies include `DRX_UCODE_MAGIC_WORD`, `DRX_UCODE_CRC_FLAG`, `DRX_UCODE_MAX_BUF_SIZE`, `struct drxu_code_block_hdr`, big-endian word layout, and aux block version macros such as `DRX_ISMCVERTYPE()`.
- Register and bitfield constants for SCU/QAM/FEC/IQM/ATV/AUD/ORX/SIO are required for almost every operation and are defined in the same file's earlier generated registermap patches or included headers.
- Compile-time configuration changes behavior through `#ifndef DRXJ_VSB_ONLY`, `DRXJ_SIGNAL_ACCUM_ERR`, and `DJH_DEBUG`.
- The chunk relies on default global templates defined earlier: `drxj_default_demod_g`, `drxj_default_addr_g`, `drxj_default_comm_attr_g`, `drxj_data_g`, and `drxj_default_aud_data_g`.

## Risks And Failure Modes

- The chunk begins at the `rw_error` label for `qam64auto()` from the previous chunk. Any per-function analysis of QAM64 auto-lock needs the preceding lines for the full state machine.
- `ctrl_get_qam_sig_quality()` reuses variables `e` and `m` for Viterbi, RS, and post-RS calculations. Later bit-count updates use the final value of `e`, so understanding whether this is intentional requires checking original algorithm expectations and all call sites.
- QAM RS counters are explicitly read non-atomically. The code notes that values may contain unrelated measurement-period information if hardware updates between reads.
- QAM MER sets `qam_sl_mer = 0` when error power is zero. In many signal-quality formulas zero error power implies very high MER, so this may be a hardware-specific convention or a legacy bug.
- Several integer calculations can overflow or lose precision: bandwidth derives from `symbolrate * bw_rolloff_factor`, QAM error calculations use shifts based on firmware-provided exponents, post-RS BER multiplies by `742686`, and strength scaling uses integer division.
- `set_qam_channel()` mutates caller-provided `channel` during auto probing. It mostly restores `constellation`, but intermediate mirror and `ext_attr` state can remain changed according to acquisition attempts.
- `ctrl_sig_quality()` for QAM does not gate stats collection on lock status in this chunk, unlike VSB. It will call QAM stats helpers for QAM standards regardless of `lock_status`.
- `drx39xxj_read_status()` may use an uninitialized `lock_status` if `ctrl_lock_status()` fails before assigning a value. It logs and clears `*status`, but still enters the switch and calls `ctrl_sig_quality(demod, lock_status)`.
- `drx39xxj_set_powerstate()` returns `0` even when `ctrl_power_mode()` fails, hiding power-state errors from DVB core callers.
- `drx39xxj_i2c_gate_ctrl()` also returns `0` after `ctrl_i2c_bridge()` failure, though it logs and dumps the stack.
- `drx39xxj_set_frontend()` ignores errors from `drx39xxj_set_powerstate()`, tuner `set_params()`, tuner IF retrieval, I2C gate open/close, and final LNA disable. It maps different internal failures to `-EINVAL`, losing error detail.
- `drx_check_firmware()` bounds-checks aux block reads against the firmware size, but its version-block size check appears to require only `2 * sizeof(u16) + 2 * sizeof(u32)` while it reads one `u16` plus three `u32` values. The top-level `drx_ctrl_u_code()` loop itself does not perform the same full EOF checks before reading block headers and block payloads; it depends on earlier validation for upload and has less protection in verify mode.
- Firmware payload pointers are cast from `const u8 *` to `u8 *` and then to unaligned `__be16`/`__be32` pointers. This matches common kernel style in legacy drivers but can be alignment-sensitive on some architectures.
- `drxj_open()` temporarily sets `common_attr->is_opened = true` for firmware upload. If a failure occurs during that section, the shared `rw_error` clears it, but any helper that observes open state during the operation sees a transitional value.
- `drxj_close()` clears opened state even on power-down errors. This avoids repeated close attempts but can leave powered hardware after the software instance is considered closed.
- `drxj_set_lna_state()` always reconfigures UIO1 as read/write. This can conflict with other uses such as SAW switching if LNA support/state is not coordinated carefully.
- `ctrl_set_oob()` indexes `ext_attr->oob_trk_filter_cfg[index + 1]` after deriving `index` from frequency. Correctness depends on the table length and frequency range matching the formula exactly.

## Unresolved Cross-Chunk References

- Lines before 8992 contain the complete `qam64auto()` state machine and definitions of QAM state constants (`NO_LOCK`, `DEMOD_LOCKED`, `SYNC_FLIPPED`, `SPEC_MIRRORED`) used by `qam256auto()`.
- Earlier QAM setup helpers (`set_qam()`, `qam_flip_spec()`, QAM measurement-period setup, and QAM register constants) are required to understand why QAM64/QAM256 auto-lock transitions are sequenced this way.
- Earlier VSB helpers (`set_vsb()`, BER/MER getters, `power_down_vsb()`, `set_vsb_leak_n_gain()`) are needed to validate the VSB branch in `ctrl_set_channel()` and `ctrl_sig_quality()`.
- Earlier power and I/O helpers (`power_up_device()`, `set_iqm_af()`, `ctrl_set_cfg_mpeg_output()`, `ctrl_set_uio_cfg()`, `ctrl_uio_write()`, `ctrl_i2c_bridge()`) are required to understand the exact hardware transitions and possible error returns.
- Structure definitions for `struct drxj_data`, `struct drx_common_attr`, `struct drx_demod_instance`, `struct drx39xxj_state`, `struct drx_channel`, `struct drxoob`, and firmware record macros are outside this chunk.
- The exported frontend is only useful with external module consumers that call `drx39xxj_attach()`, and with a matching firmware file named by `DRX39XX_MAIN_FIRMWARE`.
- The chunk contains forward declarations for `drx_ctrl_u_code()` and `drxj_set_lna_state()` immediately before `drxj_open()`, but their prototypes and earlier declarations around line 1013 also need reconciliation in a full-file report.
