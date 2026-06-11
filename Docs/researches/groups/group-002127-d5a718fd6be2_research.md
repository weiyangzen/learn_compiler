## `sources/bpf-next/drivers/media/dvb-frontends/tda10021.c`
Purpose/integration: DVB-C demodulator driver for Philips TDA10021, exposing a `dvb_frontend` via `tda10021_attach()` and filling `dvb_frontend_ops` for init/tune/status/metrics/sleep/I2C-gate handling. It depends on Linux I2C, DVB frontend APIs, and `tda1002x.h` config.
Important symbols/configuration: `tda10021_state`, fixed `tda10021_inittab`, `tda10021_set_symbolrate()`, `tda10021_set_parameters()`, and QAM presets keyed by `QPSK/QAM_*`; Annex A vs C toggles roll-off through reg `0x3d`, and inversion is folded into `reg0`. Risks/study notes: heavy register magic with little validation, writes ignore intermediate failures, tuner gate helpers hardcode init-table-derived values, and `get_frontend()` reconstructs modulation as `((reg0 >> 2) & 7) + QAM_16`, which is awkward for the `QPSK` entry and worth tracing against hardware expectations.

## `sources/bpf-next/drivers/media/dvb-frontends/tda10023.c`
Purpose/integration: DVB-C demodulator driver for TDA10023, structurally similar to `tda10021.c` but with programmable clock/PLL parameters and a more elaborate scripted init path. It attaches through `tda10023_attach()` and exports a `dvb_frontend_ops` implementation.
Important symbols/configuration: `tda10023_state` stores `xtal/pll_m/pll_p/pll_n/sysclk`; `tda10023_writetab()` interprets `(reg,mask,val)` tables with embedded delays; `tda10023_set_symbolrate()` derives BDR/BDRI from `sysclk`; `tda10023_config` can override `deltaf` and TS `output_mode`. Risks/study notes: init data is position-patched (`tda10023_inittab[80]`, `[95]`), so maintenance is brittle; inversion handling is effectively forced by `tda10023_writebit(state, 0x04, 0x40, 0x40)` while older logic is disabled under `#if 0`; status/BER/UCB counters are register-driven and need datasheet cross-checking.

## `sources/bpf-next/drivers/media/dvb-frontends/tda1002x.h`
Purpose/integration: shared public header for TDA10021/TDA10023 attach APIs and board configuration structs. It is the ABI surface consumed by board drivers that instantiate these demods.
Important symbols/configuration: `struct tda1002x_config` provides `demod_address` and `invert`; `struct tda10023_config` adds clocking, TS `output_mode`, and `deltaf`; `enum tda10023_output_mode` defines TS output encodings. Risks/study notes: `TDA10023_OUTPUT_MODE_SERIAL` is explicitly “TODO: not implemented”; attach stubs are Kconfig-gated and return `NULL`, so callers must handle absent driver support cleanly.

## `sources/bpf-next/drivers/media/dvb-frontends/tda10048.c`
Purpose/integration: DVB-T demodulator driver for NXP TDA10048HN with firmware loading, PLL/sample-frequency setup, bandwidth/IF programming, TPS decoding, and DVBv3 metric adapters. It exports `tda10048_attach()` and a full `dvb_frontend_ops`.
Important symbols/configuration: large register map defines, `init_tab`, `pll_tab`, firmware constants, `tda10048_set_if()/set_phy2()/set_wref()/set_invwref()`, `tda10048_firmware_upload()`, and `tda10048_get_tps()` for modulation/FEC/guard/mode extraction. Risks/study notes: firmware size is hard-checked to `24878`, init mutates global `init_tab` entries at runtime, sample-frequency math depends on config PLL factors/defaults, and the chip identity check compares `tda10048_readreg(...) != 0x048`, which is numerically fine but stylistically suspicious.

## `sources/bpf-next/drivers/media/dvb-frontends/tda10048.h`
Purpose/integration: public configuration header for TDA10048 boards. It defines the attach contract and all board-supplied clock/IF/output options.
Important symbols/configuration: `struct tda10048_config` includes demod address, serial/parallel TS mode, firmware bulk-write size, inversion, per-bandwidth IF frequencies, crystal frequency selection, gate-disable flag, firmware bypass (`no_firmware`), and explicit PLL override knobs. Risks/study notes: config is dense and several fields must be coordinated with `pll_tab` support in the C file; unsupported IF/clock combinations will fail at runtime in `tda10048_set_if()`.

## `sources/bpf-next/drivers/media/dvb-frontends/tda1004x.c`
Purpose/integration: combined DVB-T demodulator driver for Philips TDA10045H and TDA10046H, including firmware upload paths, tuner-gate control, bandwidth programming, auto/manual tuning, and metric/status reporting. It exports both `tda10045_attach()` and `tda10046_attach()`.
Important symbols/configuration: register namespace split between shared and chip-specific addresses, `tda1004x_do_upload()/check_upload_ok()`, chip-specific init/upload helpers, `tda1004x_set_fe()` for property-to-register translation, and twin `dvb_frontend_ops` tables. Risks/study notes: code heavily encodes hardware quirks and undocumented workarounds, firmware loading can come from EEPROM or filesystem depending on chip/config, many helpers return raw negative integers inconsistently, and `tda1004x_write_mask()` does `val |= data & 0xff` instead of masking `data`, so callers rely on already-masked inputs.

## `sources/bpf-next/drivers/media/dvb-frontends/tda1004x.h`
Purpose/integration: public header for TDA10045/TDA10046 attachment plus board configuration, GPIO/AGC/IF enums, firmware callback, and the minimal internal state layout used by the C file. Board-specific headers such as `tdhd1.h` build config instances from this.
Important symbols/configuration: `struct tda1004x_config`, enums for xtal, AGC mode, GPIO policy, IF choice, TS output mode, attach prototypes, and inline `tda1004x_writereg()` wrapper that delegates to `fe->ops.write`. Risks/study notes: the firmware callback signature uses mutable `char *name`; the inline write helper assumes the frontend’s `.write` op is wired, which is only true for these demods.

## `sources/bpf-next/drivers/media/dvb-frontends/tda10071.c`
Purpose/integration: DVB-S/S2 demod+tuner combo driver for NXP TDA10071 plus CX24118A, implemented as an I2C driver with regmap, firmware command protocol, DiSEqC/LNB control, tuning, metrics, sleep/wake, and frontend provisioning through platform data. It is not a legacy attach-only helper; it probes as a real device.
Important symbols/configuration: `tda10071_cmd_execute()` serializes firmware commands through register `0x1f`; `tda10071_set_frontend()` maps DVB-S/S2 properties to firmware `CMD_CHANGE_CHANNEL`; `tda10071_init()` handles cold firmware download and warm wakeup; `tda10071_read_status()` populates DVBv5 stats in `dtv_property_cache`. Risks/study notes: many behaviors depend on undocumented firmware command semantics, platform data is mandatory, supported delivery/modcod combinations are constrained by `TDA10071_MODCOD`, and stats/counters are only refreshed on specific lock and measurement-ready conditions.

## `sources/bpf-next/drivers/media/dvb-frontends/tda10071.h`
Purpose/integration: public platform-data header for the `tda10071` I2C driver. It is the board-facing contract used before probe to pass clocking, TS mode, PLL multiplier, tuner address, and retrieve the created `dvb_frontend`.
Important symbols/configuration: `struct tda10071_platform_data`, TS mode defines, and callback `get_dvb_frontend`. Risks/study notes: this is legacy platform-data style rather than device-tree/property driven; callers must supply sane `clk`, `i2c_wr_max`, and `pll_multiplier` because the driver does not derive them.

## `sources/bpf-next/drivers/media/dvb-frontends/tda10071_priv.h`
Purpose/integration: private header for the TDA10071 driver, defining device state, firmware command IDs, modcod lookup table, register-mask helper struct, and command buffer shape. It is central to the firmware protocol layer.
Important symbols/configuration: `struct tda10071_dev`, `TDA10071_MODCOD[]`, `TDA10071_FIRMWARE`, `CMD_*` constants, and `struct tda10071_cmd`. Risks/study notes: `TDA10071_MODCOD` includes `FEC_AUTO` entries for DVB-S and DVB-S2 that both map to generic firmware modes; this table effectively bounds all accepted tuning combinations.

## `sources/bpf-next/drivers/media/dvb-frontends/tda10086.c`
Purpose/integration: DVB-S QPSK demodulator driver for Philips TDA10086 with tuner-gate control, DiSEqC/tone/voltage support, PLL/ADC/AGC initialization, symbol-rate/FEC/inversion programming, and frontend metric reporting. It exports `tda10086_attach()`.
Important symbols/configuration: `tda10086_state`, fixed `SACLK`, `tda10086_set_symbol_rate()`, `tda10086_set_fec()`, `tda10086_set_frontend()`, and a `dvb_frontend_ops` for DVB-S only. Risks/study notes: register programming is almost entirely magic constants, frequency offset computation mixes frontend-requested and tuner-reported frequency, several helpers return raw I2C status rather than normalized `-Exxx`, and lock transition changes runtime parameters (`reg 0x02`) after first lock.

## `sources/bpf-next/drivers/media/dvb-frontends/tda10086.h`
Purpose/integration: public config header for TDA10086-based boards. It exposes the attach API and the small board config struct.
Important symbols/configuration: `struct tda10086_config` carries `demod_address`, inversion policy, whether DiSEqC tone needs carrier, and xtal frequency enum. Risks/study notes: attach is Kconfig-gated; callers must match `xtal_freq` to the init code’s hardcoded PLL assumptions in `tda10086.c`.

## `sources/bpf-next/drivers/media/dvb-frontends/tda18271c2dd.c`
Purpose/integration: tuner driver for the NXP TDA18271C2, attached onto an existing frontend and implementing calibration-heavy RF tracking, PLL programming, and standard-dependent channel configuration for DVB-T/T2/C use. It installs `dvb_tuner_ops` onto the passed frontend.
Important symbols/configuration: large `tda_state` cache, low-level register helpers, calibration pipeline (`InitCal()`, `FixedContentsI2CUpdate()`, `CalcRFFilterCurve()`, `RFTrackingFiltersCorrection()`), standard selection in `set_params()`, and dependencies on tables from `tda18271c2dd_maps.h`. Risks/study notes: algorithm is stateful and table-driven with many magic timing assumptions, attach unconditionally runs `InitCal()`, and most failure handling just aborts the current sequence without rollback.

## `sources/bpf-next/drivers/media/dvb-frontends/tda18271c2dd.h`
Purpose/integration: minimal public attach header for the TDA18271C2DD tuner. It only exposes `tda18271c2dd_attach()` and a Kconfig stub.
Important symbols/configuration: the attach function takes an existing `dvb_frontend`, `i2c_adapter`, and raw I2C address. Risks/study notes: there is no separate config struct, so all policy is compiled into the implementation and map tables.

## `sources/bpf-next/drivers/media/dvb-frontends/tda18271c2dd_maps.h`
Purpose/integration: pure data header containing the tuner’s standard table and all frequency-to-parameter calibration/PLL/filter maps. `tda18271c2dd.c` includes it directly and relies on these tables for nearly every hardware decision.
Important symbols/configuration: `enum HF_S`, `m_StandardTable`, `m_BP_Filter_Map`, `m_RF_Cal_Map`, `m_KM_Map`, main/cal PLL maps, gain taper, temperature compensation, IR measurement, CID target, RF band map, and thermometer lookup arrays. Risks/study notes: this is effectively firmware-in-C; correctness depends on table integrity, and any change requires datasheet-level validation because code paths assume sentinel-terminated, monotonic maps.

## `sources/bpf-next/drivers/media/dvb-frontends/tda665x.c`
Purpose/integration: simple tuner driver for TDA665x, attaching onto a frontend and providing frequency programming, lock-status polling, and cached frequency readback through `dvb_tuner_ops`. It depends only on board-supplied arithmetic parameters from `tda665x_config`.
Important symbols/configuration: `tda665x_state`, raw `tda665x_read()/write()`, `tda665x_set_frequency()`, and config-driven reference math using `frequency_offst`, `ref_multiplier`, and `ref_divider`. Risks/study notes: the frequency limit check appears inverted (`< max || > min`), which would reject almost all valid inputs; `buf` is sized 4 but written with length 5; those are likely real bugs, not just style issues.

## `sources/bpf-next/drivers/media/dvb-frontends/tda665x.h`
Purpose/integration: public config header for the TDA665x tuner attach path. It defines the board-supplied arithmetic constants used by `tda665x.c`.
Important symbols/configuration: `struct tda665x_config` with name, I2C address, frequency limits, frequency offset, and PLL reference multiplier/divider. Risks/study notes: the implementation trusts these values directly, so bad board data will produce wrong divider programming or bad range checks.

## `sources/bpf-next/drivers/media/dvb-frontends/tda8083.c`
Purpose/integration: DVB-S QPSK demodulator driver for Philips TDA8083 with init table programming, FEC/symbol-rate setup, DiSEqC/tone/voltage support, status/BER/SNR/ucblock reporting, and frontend attach. It exports `tda8083_attach()`.
Important symbols/configuration: `tda8083_init_tab`, `tda8083_set_fec()`, `tda8083_set_symbolrate()`, DiSEqC helpers that use the demod’s FIFO/register block, and `tda8083_ops` limited to DVB-S. Risks/study notes: inversion handling is effectively unimplemented except for accepting `INVERSION_AUTO`; many tune operations blindly re-kick registers `0x00 = 0x3c/0x04`; symbol-rate limits and returned metrics are coarse.

## `sources/bpf-next/drivers/media/dvb-frontends/tda8083.h`
Purpose/integration: minimal public config header for TDA8083 boards. It exposes the demod I2C address and attach prototype.
Important symbols/configuration: `struct tda8083_config { u8 demod_address; }` and the Kconfig-gated `tda8083_attach()` declaration/stub. Risks/study notes: all board variability beyond the address must be handled elsewhere; there are no knobs for inversion, TS mode, or tuner topology.

## `sources/bpf-next/drivers/media/dvb-frontends/tda8261.c`
Purpose/integration: tuner driver for TDA8261 (QPSK/8PSK range), attached to an existing frontend and offering frequency programming, lock polling, and cached frequency via `dvb_tuner_ops`. It is a small PLL-wrapper implementation.
Important symbols/configuration: `div_tab[]`, `ref_div[]`, `tda8261_set_params()` computing divider `N` from requested L-band frequency and configured step size, and `tda8261_attach()` which sets frontend tuner ops. Risks/study notes: frequency units are kHz/MHz style rather than Hz in some comparisons and logs, so callers must match expectations; the driver does not expose bandwidth or IF configuration.

## `sources/bpf-next/drivers/media/dvb-frontends/tda8261.h`
Purpose/integration: public config/header for TDA8261. It defines allowed step sizes and the attach interface.
Important symbols/configuration: `enum tda8261_step`, `struct tda8261_config` with raw tuner address and step-size selection, plus Kconfig stubs. Risks/study notes: all PLL behavior in the C file is keyed off `step_size`; unsupported or wrong board step choice directly changes the divider and tune grid.

## `sources/bpf-next/drivers/media/dvb-frontends/tda8261_cfg.h`
Purpose/integration: helper header with thin wrappers around tuner ops for frequency get/set and a stub bandwidth getter; likely intended for inclusion by a board or demod driver that wants static inline-ish glue without separate compilation. It is not a standalone driver.
Important symbols/configuration: `tda8261_get_frequency()`, `tda8261_set_frequency()`, and `tda8261_get_bandwidth()` returning a fixed `40000000`. Risks/study notes: `tda8261_set_frequency()` ignores its `frequency` argument and simply calls `set_params()` against the property cache, so callers must pre-populate `dtv_property_cache.frequency`.

## `sources/bpf-next/drivers/media/dvb-frontends/tda826x.c`
Purpose/integration: tuner driver for Philips TDA8262/TDA8263 DVB-S tuners, attached to an existing frontend with optional loopthrough handling. It implements sleep, tuning, and cached frequency readback.
Important symbols/configuration: `tda826x_priv`, `tda826x_set_params()` computing MHz-based divider and analog bandwidth from symbol rate, and `tda826x_attach()` which probes presence by reading two bytes through the frontend’s I2C gate. Risks/study notes: bandwidth formula is approximate and hardcoded for 0.35 rolloff, tuner programming is pure magic constants, and attach assumes the readback status bit layout without chip-ID verification.

## `sources/bpf-next/drivers/media/dvb-frontends/tda826x.h`
Purpose/integration: public attach header for TDA826x tuners. It documents the attach parameters and provides Kconfig-gated stubs.
Important symbols/configuration: `tda826x_attach(struct dvb_frontend *fe, int addr, struct i2c_adapter *i2c, int has_loopthrough)`. Risks/study notes: no config struct means all policy is encoded in the caller arguments and the implementation defaults.

## `sources/bpf-next/drivers/media/dvb-frontends/tdhd1.h`
Purpose/integration: board-specific static glue for the ALPS TDHD1-204A tuner/demod combination, supplying a pre-filled `tda1004x_config` and a tuner `set_params` routine for the board’s PLL. It is a header-only board fragment rather than a driver module.
Important symbols/configuration: `alps_tdhd1_204a_config`, forward declaration for `alps_tdhd1_204_request_firmware()`, and `alps_tdhd1_204a_tuner_set_params()` which programs tuner address `0x61` using frontend property frequency. Risks/study notes: this helper directly toggles the demod I2C gate but never closes it on success, so the surrounding caller must manage gate state; supported frequency bands are narrowly hardcoded.

## `sources/bpf-next/drivers/media/dvb-frontends/ts2020.c`
Purpose/integration: regmap-based I2C tuner driver for Montage TS2020/TS2022, attachable through legacy `ts2020_attach()` or direct I2C probe. It handles chip detection, init/sleep, PLL and LPF programming, optional clock/loopthrough configuration, and periodic signal-strength estimation derived from tuner gain.
Important symbols/configuration: `ts2020_priv`, `ts2020_set_params()` with integer-N PLL math and LPF sizing, tuner-gate/regmap lock hooks, `ts2020_stat_work()` for DVBv5 strength updates, and chip-specific branches for TS2020 vs TS2022. Risks/study notes: metric reporting depends on optional demod AGC PWM callback, polling is asynchronous unless `dont_poll` is set, and legacy attach creates a transient `i2c_client` with platform data rather than using firmware/DT matching.

## `sources/bpf-next/drivers/media/dvb-frontends/ts2020.h`
Purpose/integration: public config header for TS2020/TS2022 attach users. It describes the tuner address, loopthrough/clock options, polling policy, frontend pointer, and AGC callback.
Important symbols/configuration: `struct ts2020_config`, `TS2020_CLK_OUT_*` defines, `frequency_div`, `dont_poll`, `get_agc_pwm`, and the legacy attach prototype. Risks/study notes: comment explicitly says not to add new `ts2020_attach()` users and to use I2C bindings instead; `attach_in_use` is a driver-private flag carried in public config.

## `sources/bpf-next/drivers/media/dvb-frontends/tua6100.c`
Purpose/integration: DVB-S PLL tuner driver for Infineon TUA6100, attached to an existing frontend with sleep/tune/get-frequency ops. It uses demod I2C-gate callbacks around all tuner transfers.
Important symbols/configuration: `tua6100_set_params()` derives three small register blocks from requested L-band frequency using fixed `_R_VAL/_P_VAL/_ri` constants, and `tua6100_attach()` probes by issuing a simple read transaction. Risks/study notes: arithmetic and register packing are hardcoded for one PLL configuration, gate control is toggled repeatedly around each write message, and probe only tests bus responsiveness, not an explicit chip ID.
