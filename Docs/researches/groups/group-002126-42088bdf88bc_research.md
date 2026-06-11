## `sources/bpf-next/drivers/media/dvb-frontends/stv0910.c`
- Main DVB-S/DVB-S2 demodulator driver for STV0910. It owns demod state, shared chip state for dual-demod chips (`struct stv_base`), attach/probe/init, tuning, lock/status reporting, BER/SNR/strength estimation, TS output control, and DiSEqC tone/command handling.
- Important symbols: `struct stv`/`struct stv_base`, `receive_mode`, `write_reg`/`read_reg`/`write_field`, `SET_FIELD`/`SET_REG`, `start`, `stop`, `read_status`, `get_frontend`, `gate_ctrl`, `stv0910_attach`. `regoff` and `nr` select P1 vs P2 register banks; `stvlist` deduplicates shared base state per `(i2c, addr)`.
- Signal quality logic is table-driven: `s1_sn_lookup`, `s2_sn_lookup`, `padc_lookup`, `table_lookup`, `get_bit_error_rate_*`, `dvbs2_nbch`, `get_optim_cloop`. DVB-S2 tracking and BER scaling are dynamically reconfigured after first lock.
- Integration role: exposes `dvb_frontend_ops` with hardware tuning (`DVBFE_ALGO_HW`), uses tuner callbacks through `fe->ops.tuner_ops.set_params`, and arbitrates tuner access via the STV0910 internal I2C repeater in `gate_ctrl`.
- Risks: many register reads/writes ignore return values, so I2C faults can silently degrade state; the global `stvlist` has no visible global lock; behavior depends heavily on magic register sequences/workarounds and lookup tables; `get_optim_cloop` clamps high `mod_cod` oddly (`>= FE_32APSK_910`) and assumes table layout stays synchronized with enums.
- Study notes: the tune path is `set_parameters` -> tuner set -> `start` -> polling via `tune`/`read_status`; first-lock handling in `read_status` is where mode-specific BER counters, MATYPE parsing, and TS reset happen.

## `sources/bpf-next/drivers/media/dvb-frontends/stv0910.h`
- Public attachment/config header for the STV0910 demodulator.
- `struct stv0910_cfg` carries clock/address/transport configuration: `clk`, `adr`, `parallel`, `rptlvl`, `single`, `tsspeed`.
- Integration role: board drivers call `stv0910_attach(i2c, cfg, nr)` to obtain a `dvb_frontend *`; the inline fallback returns `NULL` and logs if `CONFIG_DVB_STV0910` is unreachable.
- Risk/study note: the header exposes only attach-time knobs, so most demod behavior is fixed inside `stv0910.c`; `nr` is semantically important because the implementation maps it to the P1/P2 register bank.

## `sources/bpf-next/drivers/media/dvb-frontends/stv0910_regs.h`
- Generated-style register/field definition header for the STV0910, covering global registers plus duplicated P1/P2 demod register spaces.
- Important pattern: `RSTV0910_*` macros are raw 16-bit register addresses; `FSTV0910_*` encodes register address, bit offset, and mask into one constant consumed by `write_field` in `stv0910.c`.
- Integration role: this file is the ABI between driver logic and hardware programming sequences. It defines all offsets used for tuning, TS output, BER counters, DiSEqC, PLL/mclock setup, and multistream filtering.
- Risks: correctness is entirely macro-driven, so any bad field encoding corrupts unrelated bits; there is extensive P1/P2 duplication and many magic values depend on these constants matching the datasheet exactly.
- Study notes: `STV0910_NBREGS` and `STV0910_NBFIELDS` signal that this was likely machine-generated from vendor register metadata.

## `sources/bpf-next/drivers/media/dvb-frontends/stv6110.c`
- Satellite tuner driver for the STV6110. It manages an 8-byte register cache, attachment/init, LO frequency synthesis, LPF bandwidth calibration, and basic tuner ops.
- Important symbols: `struct stv6110_priv`, `stv6110_write_regs`/`read_regs`, `stv6110_set_frequency`, `stv6110_set_bandwidth`, `carrier_width`, `stv6110_set_params`, `stv6110_attach`. `mclk`, `clk_div`, and `gain` are key attach-time parameters.
- Integration role: plugs into an existing frontend by copying `stv6110_tuner_ops` into `fe->ops.tuner_ops`; uses `fe->ops.i2c_gate_ctrl` to reach the tuner through a demod-controlled repeater.
- Frequency programming computes `p`, `presc`, `r_div_opt`, and `divider`, then triggers VCO calibration; bandwidth programming updates `CTRL3.CF` and polls `STAT1.CALRCSTRT`.
- Risks: I2C helpers always return `0` even when `i2c_transfer` fails, so upper layers may believe programming succeeded; there is little bounds/error reporting beyond debug logs; `abssub` has a stray trailing semicolon but is harmless.
- Study notes: this is a lightweight cached-register driver; compare its frequency/bandwidth math with `stv6110x.c` because the chips are closely related but surfaced through different APIs.

## `sources/bpf-next/drivers/media/dvb-frontends/stv6110.h`
- Public header for STV6110 tuner attachment.
- Defines register indices `RSTV6110_*` for the tuner’s 8-byte map and `struct stv6110_config` with `i2c_address`, `mclk`, `gain`, and `clk_div`.
- Integration role: board/demod drivers call `stv6110_attach(fe, config, i2c)`; the fallback stub logs a warning when `CONFIG_DVB_STV6110` is off.
- Study note: the register indices are byte offsets, not hardware addresses; the implementation relies on them as cache array indices.

## `sources/bpf-next/drivers/media/dvb-frontends/stv6110x.c`
- Alternate STV6110(A) tuner driver that supports both direct attach and Linux `i2c_driver` probe/remove paths, and exposes a device-control vtable rather than only `dvb_tuner_ops`.
- Important symbols: `struct stv6110x_state`, `stv6110x_devctl`, `stv6110x_attach`, `stv6110x_probe`, `stv6110x_set_frequency`, `stv6110x_set_bandwidth`, `stv6110x_set_mode`, `stv6110x_get_status`. Register manipulation is macro-based via `STV6110x_SETFIELD`/`GETFIELD`.
- Integration role: sets `frontend->tuner_priv`, installs minimal `dvb_tuner_ops`, and returns a `stv6110x_devctl` table so other drivers can call richer tuner control methods directly.
- Frequency/bandwidth code mirrors STV6110 concepts: choose divider/prescaler, program `N_DIV` and `R_DIV`, trigger VCO or RC calibration, and poll `STAT1`.
- Risks: some helper return values are ignored inside higher-level setters; `stv6110x_set_refclock` takes a divisor selector, not an actual Hz clock despite the name; direct `probe` path depends on `platform_data`, which is legacy and board-specific.
- Study notes: this driver splits policy between generic frontend ops and an out-of-band control interface, so callers may bypass standard DVB tuner callbacks.

## `sources/bpf-next/drivers/media/dvb-frontends/stv6110x.h`
- Public interface for the STV6110x tuner family.
- `struct stv6110x_config` carries I2C address, reference clock, clock divider, owning frontend, and a callback slot to retrieve the device-control table after probe.
- `struct stv6110x_devctl` is the real API surface: init/sleep/mode/frequency/bandwidth/BB gain/refclk/status methods, all operating on `struct dvb_frontend *`.
- Integration role: `stv6110x_attach` returns a `const struct stv6110x_devctl *`; the Kconfig-disabled stub returns `NULL`.
- Study note: unlike `stv6110.h`, this header is designed for callers that want explicit tuner RPC-style control rather than only standard DVB tuner ops.

## `sources/bpf-next/drivers/media/dvb-frontends/stv6110x_priv.h`
- Private support header for the STV6110x driver.
- Defines logging levels and the `dprintk` macro, bitfield helpers (`STV6110x_SETFIELD`, `STV6110x_GETFIELD`), frequency/divider helper macros (`R_DIV`, `REFCLOCK_kHz`, `REFCLOCK_MHz`), retry count `TRIALS`, and `struct stv6110x_state`.
- Integration role: centralizes state layout and register-field manipulation used by `stv6110x.c`.
- Risks: `REFCLOCK_*` macros capture the local identifier `stv6110x`, so they are context-sensitive; `dprintk` severity comparisons are unconventional and easy to misread.
- Study note: the field macros depend on matching `OFFST_`/`WIDTH_` definitions from `stv6110x_reg.h`, so those files must stay in lockstep.

## `sources/bpf-next/drivers/media/dvb-frontends/stv6110x_reg.h`
- Register/bitfield metadata for the STV6110x 8-byte register map.
- Important content: byte indices (`STV6110x_CTRL1`..`STAT3`) and corresponding `OFFST_`/`WIDTH_` definitions for every bitfield used by the private macros.
- Integration role: this header is the schema behind all `STV6110x_SETFIELD`/`GETFIELD` calls in `stv6110x.c`.
- Risk/study note: there is no validation layer; a wrong width/offset silently breaks programming and readback across the whole tuner control path.

## `sources/bpf-next/drivers/media/dvb-frontends/stv6111.c`
- Satellite tuner driver for STV6111 with richer RF-strength estimation than the older STV6110 drivers. It handles register programming, LO/bandwidth calibration, and converts AGC readings into approximate gain/strength using multiple lookup tables.
- Important symbols: `struct stv`, `init_state`, `set_lof`, `set_bandwidth`, `set_params`, `get_rf_strength`, `wait_for_call_done`, and the gain lookup tables (`lnagain_*`, `gain_*`).
- Integration role: attaches to an existing frontend, copies `tuner_ops`, and uses `fe->ops.i2c_gate_ctrl` around tuner transactions. `set_params` requires `SYS_DVBS` or `SYS_DVBS2`.
- The tuner state caches 11 registers and stores `ref_freq` plus current tuned `frequency`; `set_lof` computes PLL divisor/fractional terms and toggles between LNA NF and IIP3 mode depending on post-calibration status.
- Risks: many write/read paths ignore returned errors after opening the gate; magic register defaults and calibration bits are undocumented here; `get_rf_strength` depends on empirical tables and frequency tilt correction, so accuracy is hardware-profile specific.
- Study notes: unlike `stv6110*`, this driver exposes `get_rf_strength`, making it relevant to demods such as `tc90522.c` that let the tuner populate RSSI into the shared frontend property cache.

## `sources/bpf-next/drivers/media/dvb-frontends/stv6111.h`
- Public attach header for the STV6111 tuner.
- Exposes `stv6111_attach(fe, i2c, adr)` and a Kconfig-disabled inline stub that logs and returns `NULL`.
- Integration role: very small board-facing API; all behavior beyond the I2C address is fixed in `stv6111.c`.
- Study note: this header intentionally does not expose a config struct, unlike STV0910/STV6110/STV6110x.

## `sources/bpf-next/drivers/media/dvb-frontends/tc90522.c`
- Toshiba TC90522 demodulator driver for ISDB-S and ISDB-T submodules. It explicitly assumes chip initialization/configuration is performed elsewhere before this driver’s `init()`.
- Important symbols: `struct tc90522_state`, `reg_write`/`reg_read`, `tc90522_set_frontend`, `tc90522_init`, `tc90522_sleep`, `tc90522s_get_frontend`, `tc90522t_get_frontend`, and the tuner-I2C bridge `tc90522_master_xfer`. The driver exposes separate frontend op tables for satellite and terrestrial variants.
- Integration role: each submodule is probed as its own I2C device (`tc90522sat` or `tc90522ter`), creates a child `tuner_i2c` adapter that tunnels tuner transactions through demod register `0xfe`, and returns both `fe` and `tuner_i2c` via `struct tc90522_config`.
- Status/metric paths are demod-specific: satellite and terrestrial variants decode frontend properties from different register blocks and compute CNR with polynomial approximations; tuner RSSI is delegated to `fe->ops.tuner_ops.get_rf_strength`.
- Risks: large hidden dependency on parent firmware/board-specific init; several interpretations are marked config-dependent or incomplete; tuner-through-I2C path allocates message arrays dynamically and can split reads depending on `split_tuner_read_i2c`.
- Study notes: this file is a good example of a demod that is not fully standalone; the comments are part of the contract and explain why normal `init` is just wakeup + AGC enabling.

## `sources/bpf-next/drivers/media/dvb-frontends/tc90522.h`
- Public config header for the TC90522 demodulator submodules.
- Defines two I2C device type names (`TC90522_I2C_DEV_SAT`, `TC90522_I2C_DEV_TER`) and `struct tc90522_config` with output slots for `fe` and `tuner_i2c` plus the input quirk flag `split_tuner_read_i2c`.
- Integration role: parent drivers populate this config as `platform_data`, probe the proper submodule type, then receive the frontend and tunneled tuner adapter from the driver.
- Study note: the header documents the architectural model clearly: one physical TC90522 contains multiple independently addressed demod submodules, each treated as a separate frontend device.
