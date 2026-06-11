## `sources/bpf-next/drivers/media/dvb-frontends/stb6100.c`
- Purpose: DVB-S tuner driver for the STB6100 silicon tuner. It implements `dvb_tuner_ops` callbacks, low-level I2C register access, PLL/bandwidth programming, and attach/release glue.
- Important symbols: `stb6100_read_regs/read_reg/write_reg[_range]`, `stb6100_set_frequency`, `stb6100_set_bandwidth`, `stb6100_get_frequency`, `stb6100_get_status`, `stb6100_ops`, `lkup[]` (frequency-to-OSM/VCO settings), `stb6100_template[]` (register normalization masks).
- Dependencies: Linux I2C core, DVB frontend/tuner APIs, register/bit definitions from `stb6100.h`, and `struct stb6100_config`/`struct stb6100_state`.
- Integration role: Attached into an existing demod `dvb_frontend` via `stb6100_attach()`, filling `fe->tuner_priv` and replacing `fe->ops.tuner_ops`. `set_params()` consumes `dtv_property_cache` frequency/bandwidth and is intended to be called by demod drivers.
- Risks: `stb6100_get_status()` returns status bits instead of writing `*status`; `stb6100_set_params()` ignores errors from frequency/bandwidth setters; `stb6100_read_reg()` validates `reg` only after `i2c_transfer()` and ignores its return code; `stb6100_init()` hardcodes a 27 MHz reference and overwrites `config->refclock`; multiple `msleep()` comments explicitly note concurrency hazards; `sleep()` is a stub.
- Study notes: Frequency synthesis math is split into ODIV/PSD2/NI/NF programming. The driver heavily relies on undocumented magic register values and normalization masks, so `stb6100_template[]` and the order in `stb6100_set_frequency()` are the core bring-up path.

## `sources/bpf-next/drivers/media/dvb-frontends/stb6100.h`
- Purpose: Public register map, bit masks, config/state structs, helper range macros, and attach declaration for the STB6100 tuner.
- Important symbols: register IDs `STB6100_LD`..`STB6100_TEST3`, field masks like `STB6100_VCO_ODIV`, `STB6100_K_PSD2`, `STB6100_F_F`, `STB6100_NUMREGS`; structs `stb6100_config` and `stb6100_state`.
- Dependencies: DVB frontend headers and Kconfig guard `CONFIG_DVB_STB6100`.
- Integration role: Shared contract between the tuner implementation and any demod/wrapper code that attaches or manipulates the tuner.
- Risks: `INRANGE`/`CHKRANGE` are generic macros with integer semantics only; `stb6100_state` stores both frontend wiring and runtime tune state, so callers must treat it as driver-private.
- Study notes: This header contains nearly all hardware-visible ABI for the tuner driver. The `IS_REACHABLE()` stub keeps board drivers buildable when the tuner is disabled.

## `sources/bpf-next/drivers/media/dvb-frontends/stb6100_cfg.h`
- Purpose: Thin helper wrappers around tuner `get_frequency`, `set_params`, and `get_bandwidth`/`set_bandwidth`.
- Important symbols: `stb6100_get_frequency`, `stb6100_set_frequency`, `stb6100_get_bandwidth`, `stb6100_set_bandwidth`.
- Dependencies: `dvb_frontend_ops`, `dvb_tuner_ops`, and `dtv_property_cache`.
- Integration role: Lets other code adjust only one logical tuner property at a time by temporarily zeroing the other field in `dtv_property_cache` before calling `tuner_ops->set_params()`.
- Risks: No I2C gate handling; wrappers trust `set_params()` side effects and restore cached fields only after the call; errors are logged generically as “Invalid parameter”.
- Study notes: These helpers are policy shims, not hardware code. They assume the tuner implements a combined `set_params()` rather than dedicated frequency/bandwidth callbacks.

## `sources/bpf-next/drivers/media/dvb-frontends/stb6100_proc.h`
- Purpose: Same wrapper pattern as `stb6100_cfg.h`, but with optional `frontend_ops->i2c_gate_ctrl()` around tuner accesses.
- Important symbols: `stb6100_get_freq`, `stb6100_set_freq`, `stb6100_get_bandw`, `stb6100_set_bandw`.
- Dependencies: DVB frontend/tuner ops plus demod-provided I2C gate control.
- Integration role: Suitable for demods where tuner traffic must pass through a gated I2C bridge.
- Risks: Gate close is skipped on early error paths; wrappers still depend on the tuner’s combined `set_params()` behavior and mutate `dtv_property_cache` in place.
- Study notes: Compared with `stb6100_cfg.h`, the only substantive difference is gate control. This split suggests board-specific integration styles elsewhere in the tree.

## `sources/bpf-next/drivers/media/dvb-frontends/stv0288.c`
- Purpose: DVB-S demodulator driver for STV0288 with register I2C access, DiSEqC/tone control, init table programming, status/metrics reads, and frontend tuning.
- Important symbols: `stv0288_state`, `stv0288_writeregI/readreg`, `stv0288_set_symbolrate`, `stv0288_send_diseqc_msg`, `stv0288_set_frontend`, `stv0288_i2c_gate_ctrl`, `stv0288_inittab`, `stv0288_ops`.
- Dependencies: DVB frontend core, demod I2C, tuner callbacks via `fe->ops.tuner_ops.set_params`, optional board hook `config->set_ts_params`.
- Integration role: Owns the frontend and delegates RF tuning to an attached tuner. The demod’s `set_frontend()` configures symbol rate and then searches carrier/frequency correction around the tuner-set RF.
- Risks: Many register writes ignore return values; `readreg()` returns raw data even on I2C failure; `set_frontend()` ignores tuner error returns; `read_ucblocks()` checks `errmode != STATUS_BER`, likely a copy/paste bug if UC blocks were intended to use `STATUS_UCBLOCKS`; `set_voltage()` is effectively a stub.
- Study notes: The init flow is table-driven. The acquisition loop in `stv0288_set_frontend()` is the main tuning logic: it adjusts CFR registers `0x2b/0x2c` while polling status `0x24`.

## `sources/bpf-next/drivers/media/dvb-frontends/stv0288.h`
- Purpose: Public config and attach interface for the STV0288 demodulator, plus a small write helper.
- Important symbols: `struct stv0288_config` with `demod_address`, optional `inittab`, `min_delay_ms`, `set_ts_params`; `stv0288_attach`; inline `stv0288_writereg`.
- Dependencies: DVB frontend headers and `CONFIG_DVB_STV0288`.
- Integration role: Board drivers provide clock/init-table and TS setup policy through this config and receive a ready `dvb_frontend *`.
- Risks: `inittab` is mutable `u8 *`, not `const`; the inline write helper silently does nothing if `fe->ops.write` is unset.
- Study notes: This header is thin; most hardware knowledge lives in the `.c` file’s hardcoded register table.

## `sources/bpf-next/drivers/media/dvb-frontends/stv0297.c`
- Purpose: DVB-C demodulator driver for STV0297 with direct register programming, QAM/inversion/symbol-rate control, lock orchestration, and frontend metric reporting.
- Important symbols: `stv0297_state`, `stv0297_writereg/readreg/readregs`, `stv0297_set_symbolrate`, `stv0297_set_sweeprate`, `stv0297_set_carrieroffset`, `stv0297_set_frontend`, `stv0297_get_frontend`, `stv0297_ops`.
- Dependencies: DVB frontend core, board-supplied init table from `stv0297_config`, tuner callbacks, optional `stop_during_read` transport quirk.
- Integration role: Owns the demod frontend and tunes around a tuner-programmed RF by configuring QAM mode, sweep rate, inversion, AGC/equalizer resets, and staged wait loops for acquisition.
- Risks: `dprintk` is compiled always-on because `#if 1`; many low-level helpers return `-1` instead of kernel errno; `set_frontend()` returns success even on timeout paths; no explicit protection against missing/invalid `inittab`; `i2c_gate_ctrl()` only programs on enable, not disable.
- Study notes: This file is mostly algorithmic acquisition code. The `stop_during_read` option is important hardware integration behavior: some boards require split I2C transactions with a STOP between register select and read.

## `sources/bpf-next/drivers/media/dvb-frontends/stv0297.h`
- Purpose: Public config and attach declaration for the STV0297 driver.
- Important symbols: `struct stv0297_config` with `demod_address`, `inittab`, `invert`, `stop_during_read`; `stv0297_attach`.
- Dependencies: DVB headers and `CONFIG_DVB_STV0297`.
- Integration role: Encodes board-specific init programming and I2C transport quirks for the `.c` driver.
- Risks: `inittab` is mutable `u8 *`; the config exposes bitfields for hardware quirks, so caller initialization must be exact.
- Study notes: Minimal ABI surface; all demod behavior customization flows through this config.

## `sources/bpf-next/drivers/media/dvb-frontends/stv0299.c`
- Purpose: DVB-S demodulator driver for STV0299 with tuner coordination, FEC/symbol-rate handling, DiSEqC and legacy Dish switch support, metric reads, and frontend tuning.
- Important symbols: `stv0299_state`, `stv0299_writeregI/readreg/readregs`, `stv0299_set_FEC`, `stv0299_set_symbolrate/get_symbolrate`, `stv0299_send_diseqc_msg`, `stv0299_send_legacy_dish_cmd`, `stv0299_set_frontend/get_frontend`, `stv0299_ops`.
- Dependencies: DVB frontend core, board hooks from `stv0299_config` (`set_symbol_rate`, `set_ts_params`), tuner callbacks, kernel timing APIs including `ktime` and `dvb_frontend_sleep_until`.
- Integration role: Demod-side owner of a DVB-S frontend; delegates RF tuning to a tuner and then configures inversion/FEC/symbol rate and satellite control signaling.
- Risks: `skip_reinit` exists in config but is unused in visible code; `set_frontend()` rejects `INVERSION_AUTO`; `read_ber` and `read_ucblocks` depend on `errmode` selection with mutually exclusive behavior; many helper calls ignore failures; attach accepts chip ID `0x80` after standby, which broadens detection.
- Study notes: This driver mixes demod control and LNB/switch signaling. The `mcr_reg` field preserves low bits of register `0x02` across init/sleep transitions.

## `sources/bpf-next/drivers/media/dvb-frontends/stv0299.h`
- Purpose: Public config, constants, attach declaration, and small write helper for STV0299.
- Important symbols: lock-output constants, voltage-control constants, `struct stv0299_config`, `stv0299_attach`, inline `stv0299_writereg`.
- Dependencies: DVB headers and `CONFIG_DVB_STV0299`.
- Integration role: Board integration point for master clock, init table, symbol-rate programming callback, TS setup callback, and LNB output wiring policy.
- Risks: Several board-specific bitfields (`lock_output`, `volt13_op0_op1`, `op0_off`) directly affect power signaling and must match hardware wiring.
- Study notes: `set_symbol_rate()` is delegated to the board config rather than implemented entirely in-core, which is unusual compared with the other demods here.

## `sources/bpf-next/drivers/media/dvb-frontends/stv0367.c`
- Purpose: Large multi-mode driver for STV0367 in DVB-T, DVB-C, and Digital Devices hybrid C/T configurations. It contains common register bit helpers, table-based init, demod-specific acquisition algorithms, metrics, and attach paths.
- Important symbols: common helpers `stv0367_writereg/readreg/writebits/readbits/write_table`; shared `stv0367_state`; DVB-T path `stv0367ter_*`; DVB-C path `stv0367cab_*`; DDB hybrid path `stv0367ddb_*`; attach entrypoints `stv0367ter_attach`, `stv0367cab_attach`, `stv0367ddb_attach`.
- Dependencies: `stv0367.h`, `stv0367_defs.h` default tables, `stv0367_regs.h` register/field labels, `stv0367_priv.h` enums/macros, Linux `int_log.h`, tuner callbacks including optional `get_if_frequency`.
- Integration role: Exposes three frontend personalities over the same silicon. Generic `ter` and `cab` variants use separate ops tables; the `ddb` variant dynamically switches between OFDM and QAM register contexts based on `delivery_system`.
- Risks: Very register-magic-heavy; many routines assume exact table contents and clocking; multiple paths return success after failed acquisition rather than errno; strength/SNR conversions are heuristic; hybrid mode depends on `activedemod` state consistency; several helpers conflate raw integers and signed offsets, so clock/IF config errors can cascade into bad tuning math.
- Study notes: The file has three layers: low-level masked register access, mode-specific initialization/acquisition, and board-profile specialization. For understanding behavior, start with `*_attach()`, then `*_init()`, then `*_set_frontend()`, and finally the acquisition functions `stv0367ter_lock_algo()` and `stv0367cab_algo()`.

## `sources/bpf-next/drivers/media/dvb-frontends/stv0367.h`
- Purpose: Public config and attach declarations for STV0367 DVB-T, DVB-C, and DDB hybrid frontends.
- Important symbols: clock constants `STV0367_ICSPEED_53125/58000`, `struct stv0367_config` with `demod_address`, `xtal`, `if_khz`, `if_iq_mode`, `ts_mode`, `clk_pol`, and attach functions for ter/cab/ddb.
- Dependencies: DVB headers and `CONFIG_DVB_STV0367`.
- Integration role: Caller provides oscillator/IF/TS topology once, then chooses which frontend personality to instantiate.
- Risks: `if_iq_mode`, `ts_mode`, and `clk_pol` are plain ints, so type safety is weaker than the enum definitions in `stv0367_priv.h`.
- Study notes: This is the stable board-facing ABI for the large `.c` implementation.

## `sources/bpf-next/drivers/media/dvb-frontends/stv0367_defs.h`
- Purpose: Default register tables and table-selection metadata for STV0367 generic and Digital Devices board profiles.
- Important symbols: `struct st_register`, table selectors `STV0367_DEFTAB_*` and `STV0367_TAB_*`, the concrete arrays `def0367ter`, `def0367cab`, `def0367dd_ofdm`, `def0367dd_qam`, `def0367dd_base`, and the 2D pointer table `stv0367_deftabs`.
- Dependencies: `stv0367_regs.h` for register symbols.
- Integration role: Supplies bulk init/default register programming consumed by `stv0367_write_table()` in the driver. The DDB profile splits base, OFDM, and QAM tables to support runtime mode switching.
- Risks: These tables are effectively firmware constants; errors are hard to localize because logic assumes they are correct. Comments show board-specific overrides and some historical uncertainty.
- Study notes: Treat this file as the hardware recipe book. The end-of-table sentinel is `{0x0000, 0x00}`; any missing or reordered sentinel would break init loops.

## `sources/bpf-next/drivers/media/dvb-frontends/stv0367_priv.h`
- Purpose: Private macros and enums shared internally by `stv0367.c`.
- Important symbols: utility macros `MIN`, `MAX`, `INRANGE`, `LSB/MSB/MMSB`; DVB-T state enums like `stv0367_ter_signal_type`, `stv0367_ts_mode`, `stv0367_clk_pol`, `stv0367_ter_bw`, `stv0367_ter_mode`, `stv0367_ter_if_iq_mode`; DVB-C enums `stv0367cab_mod`, `stv0367_cab_signal_type`; monitor struct `stv0367_cab_signal_info`.
- Dependencies: None beyond basic C preprocessing.
- Integration role: Defines the private semantic vocabulary used throughout the STV0367 implementation for acquisition states, TS routing, and modulation selection.
- Risks: It redefines common macros and even `NULL`, which is fragile in kernel code if included broadly; several unused enums are left under `#if 0`, showing legacy API baggage.
- Study notes: This header is key for decoding the many integer state values in `stv0367.c`. The enums explain what the acquisition functions mean when they return `FE_TER_*` or `FE_CAB_*` states.
