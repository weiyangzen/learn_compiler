## `sources/bpf-next/drivers/media/dvb-frontends/mb86a16.c`
- Purpose: Fujitsu MB86A16 DVB-S/DSS demodulator driver; implements attach, tune/search, lock/status, BER/SNR/strength/UCB reads, and DiSEqC/tone control through `dvb_frontend_ops`.
- Important symbols: `struct mb86a16_state` stores I2C handle, config, frontend, current tune params, and derived symbol-rate clocking (`master_clk`, `deci`, `csel`, `rsel`). `mb86a16_set_fe()` is the core acquisition state machine with sweep, AFC/AFCEX, DAGC, sync/Viterbi checks, and retry loops.
- Dependencies/integration: depends on Linux I2C, DVB frontend core, and register definitions from `mb86a16_priv.h`; board code integrates via `mb86a16_attach()` and supplies `set_voltage` in `mb86a16_config`.
- Risks: heavy magic-number programming with undocumented register writes; `mb86a16_read()` returns `2` on success instead of `0`, so the whole file relies on a nonstandard local contract; `dprintk()` log-level comparisons appear inverted and effectively map most enabled logs to higher-severity printk levels; `Vi_set()` ignores its `ETH`/`VIA` arguments; `mb86a16_read_ber()` uses `2 ^ timer` (bitwise XOR) instead of exponentiation; signal-strength/SNR outputs are converted twice and end up in unusual pseudo-raw encodings.
- Study notes: read `mb86a16_set_fe()` as a hand-coded acquisition algorithm rather than a simple register program. The sweep helpers (`swp_info_get*`, `swp_freq_calcuation`, `signal_det`, `freqerr_chk`) are the key to understanding how this chip searches around the requested L-band frequency.

## `sources/bpf-next/drivers/media/dvb-frontends/mb86a16.h`
- Purpose: public attach/config header for MB86A16.
- Important symbols: `struct mb86a16_config` exposes only `demod_address` and a board-supplied `set_voltage()` callback; `mb86a16_attach()` is the exported construction entry point.
- Dependencies/integration: includes DVB frontend headers and uses `IS_REACHABLE(CONFIG_DVB_MB86A16)` to provide either the real attach symbol or a stub.
- Risks: interface is intentionally narrow, so any board-specific timing/power/reset requirements must live outside this API.
- Study notes: this is the contract board drivers consume; all other chip programming details stay private in `.c` and `_priv.h`.

## `sources/bpf-next/drivers/media/dvb-frontends/mb86a16_priv.h`
- Purpose: private MB86A16 register map and bit definitions.
- Important symbols: register constants for transport output, FEC/AGC, symbol-rate/AFC/DAGC, DiSEqC/tone, status/BER, and monitor registers such as `MB86A16_SIG1`, `MB86A16_STATUS`, `MB86A16_DISTMON`.
- Dependencies/integration: consumed only by the implementation file; keeps magic register addresses out of the public header.
- Risks: naming consistency is imperfect (`Mb86A16_TSOUT_EDGE`, `Mb86A16_FEC_RSEN` differ in capitalization), and many implementation writes still bypass the symbolic names and use raw literals.
- Study notes: useful as a decoding aid while tracing `mb86a16_set_fe()` and DiSEqC helpers, but not a full abstraction layer.

## `sources/bpf-next/drivers/media/dvb-frontends/mb86a20s.c`
- Purpose: Fujitsu MB86A20S ISDB-T/ISDB-Tsb demodulator driver with initialization, tune/reset, TMCC parsing, and layered statistics collection.
- Important symbols: `struct mb86a20s_state` tracks IF, bandwidth mode, inversion, subchannel, estimated per-layer rates, cached strength time, and deferred init state. Large `mb86a20s_init1/2` tables encode USB-snooped initialization. `mb86a20s_get_frontend()` derives TMCC-layer modulation/FEC/interleaving/segment counts and updates BER/PER counter collection windows.
- Dependencies/integration: pure I2C-register driver using DVB property cache heavily; depends on tuner callbacks for `set_params()` and optionally `get_if_frequency()`, and uses I2C gate control around demod access.
- Risks: several likely bugs are visible: `mb86a20s_get_frontend()` writes `0x6d = 0x84` and then tests `rc & 0x60` without reading `0x6e`, so SB-mode detection appears broken; `mb86a20s_get_main_CNR()` reads register `0x46` twice when constructing the 16-bit value; many init values are opaque constants captured from vendor behavior; stats code is complex and stateful, so subtle counter-reset mistakes are easy.
- Study notes: the most valuable path is `set_frontend` -> `initfe` -> `read_status_and_stats` -> `get_frontend/get_stats`. This driver is notable for using DVBv5 layered statistics rather than only legacy scalar BER/SNR APIs.

## `sources/bpf-next/drivers/media/dvb-frontends/mb86a20s.h`
- Purpose: public configuration/attach header for MB86A20S.
- Important symbols: `struct mb86a20s_config` exposes frontend clock, demod I2C address, and serial-vs-parallel TS mode; `mb86a20s_attach()` is the board-facing constructor.
- Dependencies/integration: Kconfig-guarded attach stub via `IS_REACHABLE(CONFIG_DVB_MB86A20S)`.
- Risks: no reset/power GPIO hooks are exposed here, so platform integration must handle those elsewhere.
- Study notes: compare with the `.c` file’s use of `config->fclk` and `config->is_serial` during demod IF/TS setup.

## `sources/bpf-next/drivers/media/dvb-frontends/mn88443x.c`
- Purpose: Socionext MN884433/MN884434 demodulator driver for dual-mode ISDB-S and ISDB-T operation.
- Important symbols: `struct mn88443x_priv` owns one frontend plus two regmaps/I2C clients (`client_s`, `client_t`) for the chip’s satellite and terrestrial register spaces. `mn88443x_set_frontend()` switches active demod blocks, routes TS/interrupt outputs, and delegates to `mn88443x_s_*` or `mn88443x_t_*` tune/status helpers.
- Dependencies/integration: uses `regmap`, clock framework, GPIO reset, DT or platform data, and creates a dummy I2C client at `addr + 4` for the terrestrial bank. Device matching supports primary/secondary variants through `mn88443x_spec`.
- Risks: many `regmap_write()`/`update_bits()` calls ignore return values, especially during power and sleep/wake setup; ISDB-T frequency programming relies on `chip->if_freq` from DT/platform data rather than a tuner callback, so integration assumes a fixed IF; clock-buffer mode is explicitly “not supported” although partially modeled.
- Study notes: the file is structurally clean: common power/reset, separate ISDB-S and ISDB-T programming, then a thin DVB frontend wrapper. Focus on TS routing registers (`TSSET1/2/3`) and IF/NCO programming in `mn88443x_t_set_freq()`.

## `sources/bpf-next/drivers/media/dvb-frontends/mn88443x.h`
- Purpose: public config header for the MN88443x family.
- Important symbols: IF frequency constants (`DIRECT_IF_57MHZ`, `DIRECT_IF_44MHZ`, `LOW_IF_4MHZ`) and `struct mn88443x_config`, which passes `mclk`, `if_freq`, `reset_gpio`, and returns the allocated frontend via `fe`.
- Dependencies/integration: used by non-DT platform-data users; DT users instead provide properties directly in `probe()`.
- Risks: the driver mixes OF and platform-data paths, so integrators must ensure only one source of truth for clock/IF/reset.
- Study notes: this header is small because most variation is encoded in OF match data (`primary` vs `secondary`) inside the `.c` file.

## `sources/bpf-next/drivers/media/dvb-frontends/mn88472.c`
- Purpose: Panasonic MN88472 multi-standard DVB-T/T2/C demodulator driver with firmware download, three-bank regmap access, tune setup, and basic stats.
- Important symbols: `mn88472_init()` powers up the chip, conditionally downloads firmware `dvb-demod-mn88472-02.fw`, and configures TS output mode/clock. `mn88472_set_frontend()` programs delivery-system-specific demod tables, IF scaling, optional DVB-T2 stream filter, and resets the FSM. `mn88472_read_status()` derives lock, strength, CNR, and PER from different register banks depending on delivery system.
- Dependencies/integration: depends on `regmap`, `request_firmware()`, platform data (`mn88472_config`), tuner callbacks (`set_params`, mandatory `get_if_frequency`), and uses two dummy I2C clients for banks `0x1a` and `0x1c`.
- Risks: bank 2 sequential-I/O limitations are noted in probe, but correctness depends on all future register accesses respecting that constraint; delivery-system setup relies on embedded byte-string tables with no symbolic decoding; firmware absence is fatal; stats are cumulative (`+=`) and rely on hardware reset behavior between tunes.
- Study notes: the three-bank arrangement is the central architectural idea. Follow `probe()` first, then `init()`, then `set_frontend()` to understand bank ownership and firmware-vs-runtime responsibilities.

## `sources/bpf-next/drivers/media/dvb-frontends/mn88472.h`
- Purpose: public platform-data/API header for MN88472.
- Important symbols: compatibility macros for TS mode/clock names; `struct mn88472_config` with crystal frequency, TS mode, TS clock policy, maximum I2C write size, returned frontend pointer, and a callback to fetch the created `dvb_frontend`.
- Dependencies/integration: board code must fill this struct before I2C probe.
- Risks: callback-oriented API reflects older kernel board-file style; modern DT-based integration would need translation glue.
- Study notes: `i2c_wr_max` directly influences firmware chunking in `mn88472_init()`.

## `sources/bpf-next/drivers/media/dvb-frontends/mn88472_priv.h`
- Purpose: private definitions for MN88472 implementation.
- Important symbols: firmware filename constant `MN88472_FIRMWARE` and `struct mn88472_dev`, which stores the three I2C clients/regmaps, frontend, maximum write size, clock, and active/TS-mode/TS-clock flags.
- Dependencies/integration: includes firmware, regmap, int_log, and the public header.
- Risks: bitfield-like state is stored as unsigned ints, so semantics are simple but not especially type-safe.
- Study notes: this is mainly lifecycle state; register definitions are not centralized here, unlike some older drivers.

## `sources/bpf-next/drivers/media/dvb-frontends/mn88473.c`
- Purpose: Panasonic MN88473 DVB-T/T2/C demodulator driver, very similar in shape to MN88472 but with different register programming and firmware image.
- Important symbols: `mn88473_init()` loads `dvb-demod-mn88473-01.fw` if needed and initializes TS output; `mn88473_set_frontend()` computes IF registers, programs standard-specific filter/config tables, optionally sets DVB-T2 PLP stream filtering, and resets the FSM; `mn88473_read_status()` reports lock, strength, CNR, BER, and PER across DVB-T/T2/C.
- Dependencies/integration: same three-bank regmap pattern as MN88472; depends on tuner `set_params` and `get_if_frequency`, platform data `mn88473_config`, and firmware loader.
- Risks: heavy use of raw byte sequences and register literals makes reasoning/debugging difficult; probe/build path assumes platform data provides `fe`; status/stat counter accumulation again uses `+=`; firmware and runtime state are tightly coupled to chip-specific undocumented register sequences.
- Study notes: compare side-by-side with `mn88472.c`; much of the driver model is shared, but register maps and setup tables differ.

## `sources/bpf-next/drivers/media/dvb-frontends/mn88473.h`
- Purpose: public config header for MN88473.
- Important symbols: `struct mn88473_config` exposes `i2c_wr_max`, `xtal`, and returned frontend pointer `fe`.
- Dependencies/integration: leaner than MN88472’s config because no TS mode/clock callback surface is exposed here.
- Risks: lack of explicit TS-mode options in the public API means the implementation hardcodes TS configuration in `mn88473_init()`.
- Study notes: `xtal` defaults to 25 MHz in probe when not supplied.

## `sources/bpf-next/drivers/media/dvb-frontends/mn88473_priv.h`
- Purpose: private state and firmware definition for MN88473.
- Important symbols: `MN88473_FIRMWARE` and `struct mn88473_dev` with three bank clients/regmaps, frontend, write-size cap, active flag, and clock rate.
- Dependencies/integration: includes `math64`, firmware, regmap, and the public header.
- Risks: like MN88472, only minimal abstraction exists around the banked register map, so the `.c` file carries most register semantics directly.
- Study notes: this private header is intentionally small; the implementation is register-table driven.

## `sources/bpf-next/drivers/media/dvb-frontends/mt312.c`
- Purpose: Zarlink VP310/MT312/ZL10313 DVB-S demodulator driver with attach/init, tuning, DiSEqC/tone/voltage control, status, and legacy signal-quality APIs.
- Important symbols: `struct mt312_state` tracks chip ID, crystal frequency, and `freq_mult`; `mt312_initfe()` performs chip-specific reset/clock/ADC/MPEG setup; `mt312_set_frontend()` validates DVB-S properties, optionally changes system clock multiplier for VP310, programs symbol rate/FEC/inversion, then kicks acquisition.
- Dependencies/integration: raw I2C register access via `mt312_read/write`, optional tuner callbacks with I2C-gate control, and public config from `mt312.h`.
- Risks: `mt312_get_symbol_rate()` computes/logs symbol-rate information but never assigns to `*sr`, so `mt312_get_frontend()` cannot actually return symbol rate correctly; many timing assumptions are fixed sleeps/delays; legacy printk debugging dominates instead of structured device logging.
- Study notes: pay attention to chip-ID-dependent behavior: VP310/MT312/ZL10313 share the core but differ in crystal assumptions, ADC/MPEG handling, and preferred system clock multiplier.

## `sources/bpf-next/drivers/media/dvb-frontends/mt312.h`
- Purpose: public attach/config header for MT312-family demods.
- Important symbols: `struct mt312_config` provides demod I2C address and a `voltage_inverted` flag; `mt312_attach()` is Kconfig-guarded; inline helper `mt352_write()` is unrelated and not here, so this header stays focused.
- Dependencies/integration: board drivers call `mt312_attach()` and rely on frontend callbacks for tuner/DiSEqC interaction.
- Risks: configuration surface is minimal; external reset/power handling is not represented.
- Study notes: the only public board quirk modeled here is inverted LNB voltage polarity.

## `sources/bpf-next/drivers/media/dvb-frontends/mt312_priv.h`
- Purpose: MT312 private register map and chip-ID definitions.
- Important symbols: full `enum mt312_reg_addr` for QPSK/FEC/AGC/DiSEqC/monitor/control registers, plus `enum mt312_model_id` for VP310, MT312, and ZL10313.
- Dependencies/integration: central dependency for the implementation file’s raw register I/O helpers.
- Risks: some register aliases overlap numerically (`HW_CTRL = 84`, `MPEG_CTRL = 85` reuse numbers in the enum), which is intentional for chip-specific banks but can confuse static reading.
- Study notes: this header is essential when decoding `mt312_initfe()` and `mt312_set_frontend()` writes.

## `sources/bpf-next/drivers/media/dvb-frontends/mt352.c`
- Purpose: Zarlink MT352 DVB-T demodulator driver implementing attach/init, tune parameter programming, status, and legacy BER/SNR/strength/UCB APIs.
- Important symbols: `struct mt352_state` contains I2C handle plus copied `mt352_config`. `mt352_set_parameters()` translates DVB-T properties into TPS bits, nominal-rate/input-frequency registers, and either demod-only or tuner-assisted programming depending on `config.no_tuner`.
- Dependencies/integration: raw I2C register access; optional tuner `set_params`/`calc_regs`; board-specific `demod_init()` callback is mandatory and invoked from `mt352_init()` after a hard reset.
- Risks: `mt352_read_register()` returns raw `i2c_transfer` return codes on error instead of a normalized negative errno, and many callers do not robustly check negative paths; register programming uses compact positional buffers and magic constants; `mt352_get_parameters()` infers current state from received TPS and heuristic bandwidth mapping.
- Study notes: this is an older-style frontend driver where board-specific initialization remains outside the core through `demod_init()`. Understanding `set_parameters()` requires mapping TPS bit packing to DVB-T enums.

## `sources/bpf-next/drivers/media/dvb-frontends/mt352.h`
- Purpose: public config/attach header for MT352.
- Important symbols: `struct mt352_config` exposes demod address, ADC/IF frequencies in kHz, `no_tuner`, and mandatory `demod_init()` callback. `mt352_attach()` is Kconfig-guarded; inline helper `mt352_write()` forwards to `fe->ops.write`.
- Dependencies/integration: designed for board drivers that may either let the demod control a tuner over the secondary I2C path or run in no-tuner mode.
- Risks: public API assumes a callback-heavy legacy integration model; comments indicate defaults but code trusts callers heavily.
- Study notes: the inline `mt352_write()` helper is a small convenience layer used by external board code to send raw register sequences through the frontend.

## `sources/bpf-next/drivers/media/dvb-frontends/mt352_priv.h`
- Purpose: private MT352 register map and helpers.
- Important symbols: register enum covers status/interrupt/TPS/AGC/channel/control space; `ID_MT352` identifies the chip; `msb()`/`lsb()` helpers and `IF_FREQUENCYx6` support frequency calculations.
- Dependencies/integration: heavily used by `mt352.c` for symbolic register references.
- Risks: the constant `IF_FREQUENCYx6` bakes in a default IF assumption used by `mt352_get_parameters()`, so returned frequency depends on this legacy model.
- Study notes: start here when decoding `mt352_set_parameters()` buffer layout and `mt352_get_parameters()` reverse mapping.
