## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_top.c`
- Purpose: top-level DVB-T/T2 frontend wrapper for Sony CXD2880, bridging Linux `dvb_frontend_ops` to Sony demod/tuner integration, SPI transport, tune sequencing, lock/status reads, and BER/packet statistics.
- Important symbols: `struct cxd2880_priv` holds hardware objects, tune parameters, cached measurement intervals, and last status; `cxd2880_attach()` wires SPI IO and validates chip ID; `cxd2880_set_frontend()`, `cxd2880_tune()`, `cxd2880_read_status()`, and `cxd2880_get_frontend*()` are the main DVB entry points.
- Dependencies: heavy reliance on sibling Sony support layers (`cxd2880_tnrdmd_*`, monitor helpers, SPI IO/device helpers, integration init) plus kernel DVB core, `spi`, `mutex`, `jiffies`, and `intlog2`.
- Integration role: this is the Linux-facing adaptation layer. It translates `dtv_property_cache` fields into Sony-specific tune structs, sets demod config registers, and exposes lock/SNR/strength/error counters in DVB API formats.
- Risks: `cxd2880_post_bit_err_t()` computes validity using local `bit_error` that is never assigned, so its range check is effectively dead and likely meant to use `*post_bit_err`; many `cxd2880_tnrdmd_set_cfg()` return values are ignored in BER-period setup; register access logic is highly stateful and depends on correct `delivery_system`, `state`, and SPI mutex discipline.
- Study notes: BER/packet counters are polled on dynamic intervals derived from modulation/bandwidth/L1/TPS state, not fixed periods; DVB-T and DVB-T2 paths are separate almost everywhere; `read_ber()` is a stub and real counter exposure happens through the newer DVB stats fields in `dtv_property_cache`.

## `sources/bpf-next/drivers/media/dvb-frontends/dib0070.c`
- Purpose: DiBcom DiB0070 RF tuner driver implementing I2C register access, reset/init, bandwidth programming, calibration, and a stepwise digital tuning state machine.
- Important symbols: `struct dib0070_state` keeps I2C buffers, current RF, captrim search state, tuning/LNA table pointers, and WBD calibration data; `dib0070_tune_digital()` is the core state machine; `dib0070_reset()` loads defaults and board config; `dib0070_attach()` installs `dvb_tuner_ops`.
- Dependencies: DVB tuner API, I2C core, `dib0070.h` board config, and `dibx000_common.h` for band/tune-state helpers/macros.
- Integration role: acts as a tuner behind another frontend/demod, consuming `dtv_property_cache` fields like frequency, bandwidth, and ISDB-T segment layout and programming analog RF/PLL registers accordingly.
- Risks: revision detection in `dib0070_reset()` is effectively overwritten by the unconditional `state->revision = DIB0070S_P1A`, so the driver appears to force the SBAND/P1A path regardless of probed revision; `dib0070_set_rf_output()` uses an oversized mask literal in a 16-bit path; tuning logic is full of board- and revision-specific magic constants with minimal validation.
- Study notes: tuning is not a single register write; it walks `CT_TUNER_*` states, does captrim binary search, then applies WBD/LNA/bandwidth settings; band selection comes from static `dib0070*_tuning_table` and `dib0070_lna*` tables keyed by frequency and chip flavor.

## `sources/bpf-next/drivers/media/dvb-frontends/dib0070.h`
- Purpose: public board-integration header for the DiB0070 tuner.
- Important symbols: `struct dib0070_config` defines external reset/sleep hooks, frequency offsets, clock/crystal settings, IQ inversion, optional WBD gain table, and VGA filter value; `struct dib0070_wbd_gain_cfg` is the per-frequency gain LUT element.
- Dependencies: forward declarations for `dvb_frontend` and `i2c_adapter`; Kconfig gating via `IS_REACHABLE(CONFIG_DVB_TUNER_DIB0070)`.
- Integration role: this is the contract platform drivers use to instantiate the tuner and customize board wiring/tuning quirks.
- Risks: the `#else` stub block does not provide replacements for all exported helpers declared in the enabled branch (`dib0070_get_rf_output()`, `dib0070_set_rf_output()` are missing), so disabled-driver builds may require callers to guard those uses separately.
- Study notes: the header is intentionally narrow; most behavior is driven by callback hooks and offsets rather than opaque handles or firmware blobs.

## `sources/bpf-next/drivers/media/dvb-frontends/dib0090.c`
- Purpose: large DiB0090 baseband RF tuner driver with full-chip identification, digital reset, PLL/tuning tables, calibration state machines, AGC control, WBD handling, and two registration modes (`register` and `fw_register`).
- Important symbols: `struct dib0090_state` is the full runtime object for tuning/AGC/calibration; `struct dib0090_fw_state` is a reduced firmware-access variant; `dib0090_reset()`, `dib0090_tune()`, `dib0090_gain_control()`, `dib0090_pwm_gain_reset()`, and the many calibration helpers (`*_dc_offset_*`, `*_wbd_*`, `*_captrim_*`, `*_temperature_*`) carry most of the logic.
- Dependencies: DVB tuner API, I2C, `dib0090.h`, and `dibx000_common.h`; it also depends on a demod or host calling repeated tuning/AGC steps via `frontend_tune_state` and exported helper functions.
- Integration role: this is both a tuner driver and a shared RF-control library for DiBcom-based demod stacks. It exposes extra helpers for AGC loops, DC servo, switch/VGA control, gain inspection, and special 7090 table/ramp updates.
- Risks: complexity is very high and register programming is table-driven with many undocumented magic constants; helper exports assume `fe->tuner_priv` is a full `dib0090_state`, so they are not interchangeable with `fw_register()` objects; firmware-mode I2C helpers use a very different addressing scheme that is easy to misread; behavior depends heavily on chip revision and local compile-time feature defines.
- Study notes: tuning is multi-phase and calibration-first. `dib0090_set_params()` loops until `CT_TUNER_STOP`, enforcing at least 10 ms sleep granularity; AGC is partly software-ramped using RF/BB gain tables and WBD/ADC error feedback; the driver contains multiple per-band/per-revision PLL and RF ramp tables that function as the real hardware spec.

## `sources/bpf-next/drivers/media/dvb-frontends/dib0090.h`
- Purpose: public configuration and helper API for the DiB0090 tuner family.
- Important symbols: `struct dib0090_io_config` defines PLL/clocking; `struct dib0090_wbd_slope` and `struct dib0090_low_if_offset_table` model calibration and IF offset LUTs; `struct dib0090_config` carries reset/sleep hooks, ADC callback, band offsets, clock output settings, PWM/SoC options, and optional WBD/low-IF tables.
- Dependencies: forward-declared DVB/I2C types plus `frontend_tune_state` from included media headers.
- Integration role: board drivers supply this config to `dib0090_register()` or `dib0090_fw_register()` and may later call exported helpers for AGC and tuning coordination.
- Risks: the disabled-driver stub for `dib0090_fw_register()` drops the `const` qualifier from the config argument, which is a minor API inconsistency; many helper exports imply callers must understand the tune-state machine and not treat this as a simple opaque tuner.
- Study notes: this header exposes much more operational surface than a typical tuner header because external demod code is expected to participate in gain control and calibration sequencing.

## `sources/bpf-next/drivers/media/dvb-frontends/dib3000.h`
- Purpose: minimal public header for DiB3000 frontend integration.
- Important symbols: `struct dib3000_config` only carries the demod I2C address; `struct dib_fe_xfer_ops` defines callback slots for PID parsing, FIFO control, PID programming, and tuner I2C pass-through; `dib3000mb_attach()` is the exported constructor.
- Dependencies: Linux DVB frontend definitions and Kconfig reachability checks.
- Integration role: host bridge drivers use this header to attach a DiB3000MB demod and receive transfer-control hooks implemented by the demod driver.
- Risks: despite the file comment mentioning multiple DiB3000 variants, the visible API here only exposes `dib3000mb_attach()`; other variants are split into separate headers/sources, so users need the right pairing.
- Study notes: `dib_fe_xfer_ops` is the key abstraction for USB/bridge drivers that need the demod to own PID filtering and tuner passthrough.

## `sources/bpf-next/drivers/media/dvb-frontends/dib3000mb.c`
- Purpose: DVB-T demodulator driver for the DiB3000M-B, including tuner-assisted tuning, auto-search, initialization, status/BER/SNR reads, and PID/FIFO control.
- Important symbols: `dib3000mb_set_frontend()` maps DVB properties into demod registers and optionally runs auto-search; `dib3000mb_fe_init()` performs a large default register load; `dib3000mb_get_frontend()` reconstructs TPS parameters; `dib3000mb_attach()` verifies chip IDs and fills `dib_fe_xfer_ops`.
- Dependencies: I2C, DVB frontend core, `dib3000.h`, and the register/tables/macros in `dib3000mb_priv.h`; it also relies on downstream tuner ops via `fe->ops.tuner_ops.set_params`.
- Integration role: exposes a self-contained `dvb_frontend` and also supplies bridge-facing helpers for FIFO/PID/tuner-pass control, which matters for USB designs with constrained transport bandwidth.
- Risks: TPS decoding has an apparent mapping bug where `DIB3000_FEC_5_6` is translated to `FEC_4_5`; many settings are undocumented “UNK” values from the private header; auto-search success handling recursively re-enters `dib3000mb_set_frontend()` after `get_frontend()`, so debugging tune issues requires following both programmed and discovered parameter paths.
- Study notes: sequence selection uses `dib3000_seq[auto_fft][auto_guard][auto_inv]`; initialization defaults to 8 MHz tables and later rewrites bandwidth-specific timing/filter registers once the tuner is configured.

## `sources/bpf-next/drivers/media/dvb-frontends/dib3000mb_priv.h`
- Purpose: private register map, constant tables, helper macros, and internal state definition for the DiB3000M-B demod.
- Important symbols: `rd`, `wr`, and `wr_foreach` wrap register IO; `struct dib3000_state` holds frontend state and cached timing/frequency info; the file defines nearly all register addresses, default values, and table-driven init data used by `dib3000mb.c`.
- Dependencies: `dib3000_state` embeds public `dib3000_config`; macros assume callers return `-EREMOTEIO` on write failure.
- Integration role: this file is effectively the hardware contract for `dib3000mb.c`; the `.c` file is mostly sequencing around these register definitions and lookup tables.
- Risks: `wr_foreach` only logs size mismatches and still iterates; many arrays and constants are `static` in the header, which is fine for single-user inclusion but would duplicate storage across translation units; several register names remain `UNK_*`, which limits maintainability.
- Study notes: the header contains the real tuning vocabulary: bandwidth tables, AGC bandwidth presets, impulse-noise presets, filter coefficients, lock masks, FIFO/PID register layout, and monitoring register addresses.

## `sources/bpf-next/drivers/media/dvb-frontends/dib3000mc.c`
- Purpose: driver for the DiB3000MC/P COFDM demodulator, covering chip identification, bandwidth/timing setup, AGC/PWM programming, auto-search, tuning, output mode control, tuner I2C master exposure, and PID filtering.
- Important symbols: `struct dib3000mc_state` stores config, I2C master, bandwidth/timing cache, device ID, and SFN workaround state; `dib3000mc_init()`, `dib3000mc_set_bandwidth()`, `dib3000mc_set_channel_cfg()`, `dib3000mc_autosearch_*()`, `dib3000mc_tune()`, and `dib3000mc_i2c_enumeration()` are the core flows.
- Dependencies: DVB frontend API, I2C, `dib3000mc.h`, and `dibx000_*` helpers for AGC config and tuner I2C master creation.
- Integration role: this demod can sit in more complex DiBcom stacks. It exposes a tuner-side I2C adapter, supports multi-demod enumeration/readdressing, and exports PID parsing helpers for host code.
- Risks: hierarchy/coderate programming in `dib3000mc_set_channel_cfg()` contains visibly hard-coded logic (`switch (HIERARCHY_1)`, `if (1 == 1)`, forced HP code-rate path), so hierarchical-mode handling is effectively not parameter-driven in the visible code; `read_snr()` always returns zero; register access allocates/free small buffers on every transaction.
- Study notes: auto-search programs a synthetic “search channel” then polls IRQ register `511`; the optional module parameter `buggy_sfn_workaround` alters tune-time ISI/phase-shift settings; output mode setup is central because the demod can drive high-Z, parallel TS, serial TS, FIFO, or diversity modes.

## `sources/bpf-next/drivers/media/dvb-frontends/dib3000mc.h`
- Purpose: public configuration and exported-helper header for the DiB3000MC/P demod.
- Important symbols: `struct dib3000mc_config` defines AGC configuration, impulse/phase-noise modes, PWM behavior, mobility mode, and MPEG-TS framing choice; exports include attach, I2C enumeration, tuner I2C master access, PID control, PID parse, and runtime config update.
- Dependencies: `dibx000_common.h` for AGC config and I2C master types; Kconfig stubs gate the main attach/enumeration accessors.
- Integration role: board and bridge code use this to instantiate demods, enumerate multiple chips on one bus, and access the gated tuner I2C master behind the demod.
- Risks: only the main constructor/enumeration/tuner-I2C helpers are stubbed under disabled Kconfig; `dib3000mc_pid_control()`, `dib3000mc_pid_parse()`, and `dib3000mc_set_config()` remain declared unconditionally, so build-time dependency management matters.
- Study notes: compared with `dib3000.h`, this header exposes a richer demod-side control surface because the MC/P variant participates in more of the transport and tuner-topology management.
