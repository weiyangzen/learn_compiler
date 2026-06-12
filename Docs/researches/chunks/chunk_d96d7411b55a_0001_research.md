# Chunk Research: chunk_d96d7411b55a_0001

Source: `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj.c`  
Line range: 1-8991

## Scope

This chunk covers the beginning of the DRX39xxJ frontend implementation through the start of the QAM auto-lock logic. It defines driver constants, global default state, low-level I2C/register access helpers, HI and SCU command protocols, device capability discovery, MPEG/UIO/I2C bridge configuration, common AGC/frequency helpers, complete 8VSB setup and quality helpers, and most QAM setup including constellation-specific programming and the start of `qam64auto()`.

The chunk ends inside `qam64auto()`. Its normal return is visible at line 8990, but its `rw_error:` label and any subsequent QAM auto/channel control functions are outside this chunk.

## APIs And Entry Points In This Chunk

Low-level access:
- `drxbsp_i2c_write_read()` wraps Linux `i2c_transfer()` for read-only, write-only, and combined write-read transactions. It derives `struct drx39xxj_state` from `i2c_device_addr.user_data` and uses 7-bit I2C addresses by shifting the stored address right by one.
- `drxdap_fasi_read_block()`, `drxdap_fasi_write_block()`, `drxdap_fasi_read_reg16()`, `drxdap_fasi_read_reg32()`, `drxdap_fasi_write_reg16()`, and `drxdap_fasi_write_reg32()` implement the raw FASI register protocol, including short/long address encoding, chunking by `DRXDAP_MAX_*CHUNKSIZE`, little-endian conversion for 16/32-bit words, and optional single-master sequencing.
- `drxj_dap_read_reg16()` and `drxj_dap_write_reg16()` are the main 16-bit register APIs used by the rest of the chunk. They route audio-token-ring addresses through `drxj_dap_read_aud_reg16()` / `drxj_dap_write_aud_reg16()` and all other addresses through FASI.
- `drxj_dap_atomic_read_write_block()` and `drxj_dap_atomic_read_reg32()` use HI atomic-copy commands and a small scratch buffer in HI RAM for atomic accesses up to 8 words.
- `drxj_dap_scu_atomic_read_write_block()`, `drxj_dap_scu_atomic_read_reg16()`, and `drxj_dap_scu_atomic_write_reg16()` use SCU auxiliary atomic access for SCU-space updates, mainly to avoid races while the SCU is running.

Command protocols:
- `hi_command()` writes HI parameters and command registers, waits for command completion unless the command intentionally puts HI into sleep, and reads `SIO_HI_RA_RAM_RES__A`.
- `hi_cfg_command()` builds a HI config command from cached `struct drxj_data` fields and clears the one-shot sleep bit after successful command submission.
- `init_hi()` computes timing divider, bridge delay, wake-up key, slave/bridge control, and transmit timeout values, then applies them through `hi_cfg_command()`.
- `scu_command()` serializes SCU command submission: checks `SCU_RAM_COMMAND__A` is ready, writes up to five parameters, starts the command, polls for ready with `DRXJ_MAX_WAITTIME`, reads up to four result words, and maps SCU-reported errors to `-EINVAL` or `-EIO`.

Configuration/control helpers:
- `get_device_capabilities()` unlocks protected SIO registers, reads oscillator selection and JTAG/device ID fields, and populates capability flags such as `has_lna`, `has_ntsc`, `has_btsc`, `has_oob`, `has_smatx`, `has_smarx`, `has_gpio`, and `has_irqn`.
- `power_up_device()` wakes the demodulator through a dummy I2C write to the wake-up key address, then retries dummy reads until the device responds.
- `ctrl_set_cfg_mpeg_output()` configures FEC/MPEG output, pin drive modes, serial/parallel mode, inversion, static/dynamic clocking, Reed-Solomon byte handling, and RCN/DTO/FCT rates for 8VSB and QAM.
- `set_mpegtei_handling()`, `bit_reverse_mpeg_output()`, and `set_mpeg_start_width()` apply later MPEG output refinements for TEI handling, bit order, and start pulse width.
- `ctrl_set_uio_cfg()` configures UIO pin mode and caches UIO mode in `drxj_data`; `ctrl_uio_write()` drives UIO output values after checking the cached mode and capability flags.
- `ctrl_i2c_bridge()` sends HI bridge-control commands to open or close the tuner I2C bridge.
- `smart_ant_init()` configures smart-antenna transmit mode on SMA_TX and honors `smart_ant_inverted`.

Datapath helpers:
- `adc_sync_measurement()` and `adc_synchronization()` align analog/digital clock domains by measuring IQM AF phase registers and toggling the sample edge if needed.
- `init_agc()` initializes shared AGC SCU state for 8VSB and QAM, selects standard-specific RF/IF AGC configuration objects, writes AGC thresholds/timers/gains, and initializes IQM AF RF/IF DAC outputs.
- `set_frequency()` computes IQM frequency-shifter offset from IF, residual tuner offset, RF/tuner mirror flags, ADC folding, and standard-specific positive/negative image selection. It writes `IQM_FS_RATE_OFS_LO__A` and caches `iqm_fs_rate_ofs` and `pos_image`.
- `set_agc_rf()` and `set_agc_if()` apply RF/IF AGC modes (`AUTO`, `USER`, `OFF`) using either direct or SCU-atomic register helpers, update loop gains/polarity/speed/TOP/output level, and cache the requested AGC config.
- `set_iqm_af()` enables or disables the ADC, amplifier, phase detector, IF AGC DAC, and RF AGC DAC bits in `IQM_AF_STDBY__A`.

8VSB:
- `power_down_vsb()` stops the VSB demodulator through SCU, stops FEC/VSB/IQM blocks, conditionally powers down full IQM AF for primary shutdown, and disables MPEG output.
- `set_vsb_leak_n_gain()` applies VSB equalizer/leak/gain settings.
- `set_vsb()` performs full 8VSB startup: stops blocks, resets demodulator, configures IQM FS/RC/CF, writes filter taps, initializes VSB and FEC registers, measurement periods, AGC, AFE gain, pre-SAW, MPEG output, SCU VSB params, and starts SCU/IQM/VSB/FEC.
- `get_vsb_post_rs_pck_err()`, `get_vs_bpost_viterbi_ber()`, `get_vs_bpre_viterbi_ber()`, and `get_vsbmer()` read VSB quality counters and compute packet error count, BER-like counters, and MER using `log1_times100()`.

QAM:
- `power_down_qam()` stops FEC/QAM, sends SCU QAM stop, stops either all IQM or only subblocks depending on `primary`, and disables MPEG output.
- `set_qam_measurement()` programs RS and Viterbi measurement periods/prescales for QAM signal-quality reporting, with special constants for Annex B QAM64/QAM256.
- `set_qam16()`, `set_qam32()`, `set_qam64()`, `set_qam128()`, and `set_qam256()` write constellation-specific DQ quality tables, CMA radii, FSM thresholds, loop coefficients, and signal-power references.
- `set_qam()` is the main QAM setup routine. Its `op` mask supports full setup, constellation-only setup, and spectrum-only setup. It resets blocks, sends SCU environment/parameter commands, computes symbol-rate and IQM RC values, calls `set_qam_measurement()`, applies frequency shift, initializes IQM/CF/QAM/AGC/AFE/pre-SAW state, writes annex/constellation filter taps, calls the constellation-specific helper, configures MPEG output, starts QAM demodulation, and activates IQM/QAM/FEC comm blocks.
- `qam_flip_spec()` freezes QAM control loops, atomically reads IQM FS rate registers, flips spectral polarity, negates imaginary equalizer taps, waits for target FSM state, restores control enable bits, and updates cached `iqm_fs_rate_ofs` and `pos_image`.
- `qam64auto()` starts an Annex B QAM auto-acquisition state machine. It polls `ctrl_lock_status()`, uses `ctrl_get_qam_sig_quality()` and DVBv5 CNR stats to decide when demod lock is credible, flips sync pattern after a FEC-lock wait, optionally flips spectrum when mirror mode is automatic, and extends/reset timeouts around those transitions.

## Control Flow

The visible stack is layered:

1. Raw I2C access goes through `drxbsp_i2c_write_read()`.
2. Raw register reads/writes go through FASI helpers, with chunk splitting and short/long address encoding.
3. DRXJ-aware DAP wrappers intercept audio-token-ring addresses and expose normal 16-bit read/write behavior to higher layers.
4. HI and SCU command helpers provide serialized command protocols and atomic copy/access primitives.
5. Device setup helpers discover hardware capabilities, initialize HI, wake the chip, configure pins/UIO/MPEG/bridge behavior, and program common AGC/frequency state.
6. Standard-specific paths power down/start 8VSB and QAM, using shared AGC, frequency, MPEG, and SCU helpers.

The QAM path in `set_qam()` is gated by operation flags:
- `QAM_SET_OP_ALL` runs the full reset/configure/start sequence.
- `QAM_SET_OP_CONSTELLATION` recomputes constellation/env/measurement/symbol-rate/taps and restarts demodulation.
- `QAM_SET_OP_SPECTRUM` only recomputes the frequency-shifter image selection.

Error handling is mostly fail-fast: each register/SCU/HI call checks `rc != 0`, logs with `pr_err()`, and jumps to a common `rw_error:` returning the original error. There are notable exceptions listed under risks.

## State

Persistent driver state is primarily split across:
- `struct drxj_data` (`demod->my_ext_attr`): capability flags, active standard, constellation, frequency, bandwidth, mirror/image state, signal-quality measurement parameters, HI config cache, UIO modes, IQM FS/RC offsets, AGC/pre-SAW/PGA configs for QAM/VSB/ATV, MPEG quirks, OOB/audio fields, and safe-mode/pin restore values.
- `struct drx_common_attr` (`demod->my_common_attr`): firmware settings, clock/IF/tuner parameters, current channel/standard, MPEG output config, scan state, power mode, tuner polarity, capabilities, and bootloader flag.
- `struct i2c_device_addr`: I2C address/device ID plus `user_data`, which is assumed to point at `struct drx39xxj_state` for Linux I2C and frontend property access.
- Hardware state in SIO/HI/SCU/IQM/FEC/VSB/QAM registers. Many helpers cache only selected values, so the driver assumes it is the authoritative writer for large register groups during standard setup.

Important cached fields modified in this chunk include `osc_clock_freq`, `has_*` capabilities, `mfx`, `hi_cfg_*`, `uio_*_mode`, `iqm_fs_rate_ofs`, `iqm_rc_rate_ofs`, `pos_image`, `mirror`, `fec_rs_*`, `qam_vd_*`, `curr_symbol_rate`, `qam_*_agc_cfg`, `vsb_*_agc_cfg`, `qam_pre_saw_cfg`, `vsb_pre_saw_cfg`, and `common_attr->mpeg_cfg.enable_mpeg_output`.

## Dependencies

Local headers and register maps:
- `drx39xxj.h`, `drxj.h`, `drxj_map.h`, and `drx_driver_version.h` provide struct definitions, enums, register addresses, masks, bit shifts, constants, and helper macros used throughout this chunk.

Linux/kernel APIs:
- I2C: `struct i2c_msg`, `i2c_transfer()`, and `I2C_M_RD`.
- Timing: `jiffies`, `jiffies_to_msecs()`, `msecs_to_jiffies()`, `time_is_after_jiffies()`, `msleep()`, and `usleep_range()`.
- Memory/logging: `memcpy()`, `pr_err()`, `pr_warn()`, `pr_debug()`.
- DVB frontend state: `struct dtv_frontend_properties` is accessed in `qam64auto()` through `state->frontend.dtv_property_cache`.

Internal functions defined later or outside this chunk:
- `ctrl_lock_status()` is prototyped early and used by `qam64auto()`, but its implementation is beyond this chunk.
- `ctrl_power_mode()`, `power_down_aud()`, `ctrl_set_cfg_pre_saw()`, and `ctrl_set_cfg_afe_gain()` are prototyped early and called in this chunk or by startup paths, but their implementations are beyond this chunk.
- `ctrl_get_qam_sig_quality()` is forward-declared at line 8663 and used by `qam64auto()`, but its implementation is beyond this chunk.

Conditional compilation:
- `DRXJ_VSB_ONLY` excludes most QAM functionality.
- `DRXJ_SIGNAL_ACCUM_ERR` enables `get_acc_pkt_err()`.
- `DRXDAPFASI_LONG_ADDR_ALLOWED`, `DRXDAPFASI_SHORT_ADDR_ALLOWED`, and `DRXDAP_SINGLE_MASTER` alter register-access behavior.
- `DJH_DEBUG` adds an extra debug I2C transfer path in `drxbsp_i2c_write_read()`.

## Risks And Edge Cases

- `drxj_dap_atomic_read_reg32()` returns `0` when `drxj_dap_atomic_read_write_block()` returns a negative error. That converts an atomic read failure into success and leaves `*data` built from the zero-initialized local buffer.
- `drxbsp_i2c_write_read()` returns `0` when `state->i2c == NULL`, after logging an error. Callers treat `0` as success, so a missing adapter can be masked.
- Several protected-register sequences write `SIO_TOP_COMM_KEY__A` to unlock pad/SIO registers and may return before writing the lock value back. For example, unsupported UIO capability or mode cases in `ctrl_set_uio_cfg()` and `ctrl_uio_write()` can return directly after unlocking.
- In `init_agc()`, the IF AGC polarity block appears to modify `agc_rf` instead of `agc_if` when `common_attr->tuner_if_agc_pol` is true. This may be intentional hardware coupling, but it looks suspicious because `agc_if` is the value subsequently written to `IQM_AF_AGC_IF__A`.
- Many calculations assume non-zero denominators and constrained ranges. Some functions check selected zero cases (`set_qam()`, `set_qam_measurement()`), but `frac28()` and `frac_times1e6()` themselves do not guard against division by zero.
- `get_vsbmer()` computes `log1_times100((data_hi << 6) / 52)`. When `data_hi` is zero, `log1_times100(0)` returns zero, producing a high MER value rather than an error or saturation.
- `set_qam_measurement()` computes intermediate periods with 32-bit arithmetic and documents possible counter overflow without checking it.
- The code contains many magic register constants and comments indicating temporary patches or TODOs. This raises maintenance risk because behavior depends on undocumented firmware/register-map assumptions.
- `qam_flip_spec()` performs multiple loop-freeze/tap-negation writes and only restores control state on the success path. Errors in the middle can leave QAM loops frozen or taps partially modified.
- `qam64auto()` polls every 10 ms and bases decisions on `p->cnr.stat[0].svalue > 20800`, but the provenance and validity window of that DVBv5 stat are controlled by `ctrl_get_qam_sig_quality()` outside this chunk.

## Unresolved Cross-Chunk References

- The implementation of `ctrl_get_qam_sig_quality()` is outside this chunk, but `qam64auto()` depends on it to populate `p->cnr.stat[0].svalue`.
- The implementation of `ctrl_lock_status()` is outside this chunk, but `qam64auto()` relies on `DRXJ_DEMOD_LOCK`, `DRX_LOCKED`, and `DRX_NEVER_LOCK` transitions from it.
- `ctrl_set_cfg_pre_saw()` and `ctrl_set_cfg_afe_gain()` are called by `set_vsb()` and `set_qam()` but implemented later, so the actual pre-SAW/PGA register programming and validation are not visible here.
- `ctrl_power_mode()` and `power_down_aud()` are declared here but not implemented in this chunk. Their interactions with `power_up_device()`, HI sleep config, and standard power-down paths require later chunks.
- `qam64auto()` ends at the chunk boundary with its normal `return 0;`; its error label and following auto-detection/QAM control code are not visible here.
- Public Linux DVB frontend glue, attach/release, firmware upload, and module ops are beyond this chunk, so this report cannot determine how these helpers are exposed to userspace or serialized by frontend locks.
