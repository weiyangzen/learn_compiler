## `sources/bpf-next/drivers/media/dvb-frontends/lgdt3306a.c`
LGDT3306A ATSC/QAM-B demodulator driver implementing full `dvb_frontend_ops`, low-level 16-bit register I2C access, transport-stream bus control, tuning, lock polling, SNR/BER/ucblock reporting, and optional tuner I2C mux exposure. Key state is `struct lgdt3306a_state`; important runtime knobs are module params `debug` and `forced_manual`, plus config-driven IF frequencies, MPEG mode/polarity, crystal MHz, and repeater policy.

It depends on DVB core, I2C, and `i2c-mux`; integration is via legacy `lgdt3306a_attach()` and also as an `i2c_driver` that allocates a muxed tuner adapter and returns `fe`/`i2c_adapter` through platform data. Risks/study notes: heavy use of magic register sequences, heuristic chip detection in `attach()`, `sleep()` drops errors and always returns 0, many signal metrics are empirically derived, and lock acquisition behavior differs for VSB vs QAM with repeated timed polls.

## `sources/bpf-next/drivers/media/dvb-frontends/lgdt3306a.h`
Public configuration header for the LGDT3306A driver. It defines transport-stream mode/polarity enums, `struct lgdt3306a_config` (IF kHz, repeater disable, spectral inversion flag, MPEG mode, TP timing, `xtalMHz`, output `fe` and muxed tuner adapter pointers), and the Kconfig-guarded `lgdt3306a_attach()` prototype.

Integration is by board drivers supplying platform configuration or calling the attach helper directly. Study note: `spectral_inversion` exists in config but the C file mostly programs inversion explicitly during init/tune, so consumers should verify whether the field is actually honored in the visible implementation.

## `sources/bpf-next/drivers/media/dvb-frontends/lgdt330x.c`
Shared driver for older LGDT3302/LGDT3303 VSB/QAM demods, with chip-specific init/reset/status/SNR handling behind a common `struct lgdt330x_state`. It uses byte-addressed I2C register access, per-chip init tables, modulation-specific mode programming in `lgdt330x_set_parameters()`, and DVBv5 stat population for CNR and block counters.

Dependencies are DVB core, `linux/int_log.h`, and a spawned `i2c_client` created by `lgdt330x_attach()`; the driver also exposes `get_dvb_frontend` back into platform config. Risks/study notes: lots of hardcoded register tables, LGDT3303-only modulation setup branches, several error paths only warn, and statistics/block-count math is approximate with explicit FIXME comments.

## `sources/bpf-next/drivers/media/dvb-frontends/lgdt330x.h`
Public interface for LGDT3302/LGDT3303 support. It defines `lg_chip_type`, `struct lgdt330x_config` (chip choice, serial MPEG flag, PLL/TS callbacks, optional clock polarity flip, and a driver-filled `get_dvb_frontend` callback), plus the Kconfig-guarded `lgdt330x_attach()` API.

Integration role is board-level wiring for cards that need callback-based RF path selection and DMA/TS setup around the demod. Study note: `clock_polarity_flip` only applies to LGDT3303 and maps to alternate init tables in the C file rather than a standalone register toggle.

## `sources/bpf-next/drivers/media/dvb-frontends/lgdt330x_priv.h`
Private register map for the LGDT3302/LGDT3303 driver. `enum I2C_REG` names the small 8-bit register space used by the implementation, especially status, AGC, demux, error, and packet-counter registers.

It has no behavior itself but is the ABI between the readable driver logic and raw register constants. Study note: because the main C file mixes these symbolic names with some raw literals, this header is useful for understanding only part of the register interactions.

## `sources/bpf-next/drivers/media/dvb-frontends/lgs8gl5.c`
Standalone Legend Silicon LGS-8GL5 DTMB demod driver with simple 8-bit I2C helpers, soft reset, demod start sequencing, basic lock polling, and minimal DVB frontend methods. Important symbols are `struct lgs8gl5_state`, the register macros at top, and the start/init flow that touches both the primary demod address and an unexplained secondary device at `demod_address + 2`.

Integration is direct via `lgs8gl5_attach()` and standard `dvb_frontend_ops` for DTMB. Risks/study notes: `update_reg()`/`update_alt_reg()` read then overwrite rather than mask-update, several frontend reports are hardcoded or stubbed (`read_ber`, `read_ucblocks`, fixed transmission params in `get_frontend`), and tuning supports only 8 MHz bandwidth.

## `sources/bpf-next/drivers/media/dvb-frontends/lgs8gl5.h`
Minimal public header for the LGS-8GL5 driver. It exposes `struct lgs8gl5_config` with only `demod_address` and the Kconfig-guarded `lgs8gl5_attach()` helper.

Integration is straightforward for boards that already manage tuner programming and just need a demod frontend. Study note: the tiny config surface reflects how much policy is baked into the C file’s fixed register programming.

## `sources/bpf-next/drivers/media/dvb-frontends/lgs8gxx.c`
Larger shared Legend Silicon DTMB driver covering LGS8913/LGS8GL5/LGS8G75 and some experimental variants, with product-dependent register routing, IF/ADC configuration, auto/manual mode switching, GI autodetection, signal/BER reporting, optional tuner I2C gate, and firmware download for LGS8G75. Core state is `struct lgs8gxx_state`; key module params are `debug` and `fake_signal_str`.

It integrates as a generic DTMB demod frontend via `lgs8gxx_attach()`, using `lgs8gxx_config` to describe IF clocking, ADC polarity, TS mode, tuner address, and product type. Risks/study notes: behavior is highly product-branchy with many magic registers, some metrics are synthetic or coarse (`fake_signal_str`, BER as `err_cnt * 100 / total_cnt`), firmware is mandatory for 8G75, and lock flow depends on repeated resets plus auto-detection heuristics.

## `sources/bpf-next/drivers/media/dvb-frontends/lgs8gxx.h`
Public config header for the shared LGS8GXX DTMB family driver. It defines product IDs, `struct lgs8gxx_config` (demod address, TS wiring, IF/ADC settings, ADC range, tuner slave address), and the Kconfig-guarded `lgs8gxx_attach()` prototype.

Its integration role is to let board code describe analog front-end and transport-stream wiring without exposing register details. Study note: product selection strongly changes code paths in `lgs8gxx.c`, so the `prod` value is effectively the primary mode selector.

## `sources/bpf-next/drivers/media/dvb-frontends/lgs8gxx_priv.h`
Private definitions for the LGS8GXX family driver, including `struct lgs8gxx_state` and bitfield constants for modulation, FEC, interleaver, control-frame, guard interval, and TS output encoding. These macros are used directly by the auto-detect/manual-apply logic in `lgs8gxx.c`.

This file’s integration role is explanatory and structural rather than behavioral. Study note: `curr_gi` stores guard interval as decoded physical lengths (`945`, `595`, `420`) instead of enum values, which matters when reading signal-strength code.

## `sources/bpf-next/drivers/media/dvb-frontends/lnbh24.h`
Header-only public interface for the LNBH24 supply/control IC, exposing bit definitions for the one-byte control register and the `lnbh24_attach()` prototype. The attach function is conditionally available under `CONFIG_DVB_LNBP21`, reflecting that the implementation is shared with `lnbp21.c`.

Integration role is SEC/LNB power control layered onto an existing `dvb_frontend`. Study note: the Kconfig guard name is non-obvious but matches the shared implementation file rather than a dedicated `lnbh24.c`.

## `sources/bpf-next/drivers/media/dvb-frontends/lnbh25.c`
Driver for the ST LNBH25 LNB supply controller, attaching SEC voltage control to an existing frontend by storing private I2C state in `fe->sec_priv`. Important pieces are `struct lnbh25_priv`, the `config[3]` write buffer starting at register `0x02`, `lnbh25_set_voltage()`, and post-write fault checking via `lnbh25_read_vmon()`.

Integration is simple: `lnbh25_attach()` allocates state, initializes the chip to OFF, and overrides `release_sec`/`set_voltage`. Risks/study notes: the configured I2C address is right-shifted by one before use, voltage monitor reads six status bytes but only checks the first, and the device is treated as absent if even OFF-state initialization fails.

## `sources/bpf-next/drivers/media/dvb-frontends/lnbh25.h`
Public header for the LNBH25 driver. It defines option bits for DATA2 configuration (`TEN`, `LPM`, `EXTM`), `struct lnbh25_config` (`i2c_address`, `data2_config`), and the Kconfig-guarded `lnbh25_attach()` API.

Integration role is board-level SEC setup for frontends that need external LNB power control. Study note: voltage selection itself is not part of config; runtime voltage changes are handled entirely by the frontend SEC callbacks installed by the C file.

## `sources/bpf-next/drivers/media/dvb-frontends/lnbh29.c`
Driver for the STMicroelectronics LNBH29 LNB supply controller, structurally similar to LNBH25 but with a single DATA register and two-byte config buffer. Key logic is in `lnbh29_set_voltage()` and `lnbh29_read_vmon()`, which map `SEC_VOLTAGE_*` to `LNBH29_VSEL_*`, wait for soft-start, and reject overcurrent/monitor fault states.

Integration is via `lnbh29_attach()`, which stores private state in `fe->sec_priv` and overrides `release_sec` and `set_voltage`. Risks/study notes: config address is also shifted right by one, status validation only checks `OLF|VMON`, and the driver exports with `EXPORT_SYMBOL` rather than `EXPORT_SYMBOL_GPL`.

## `sources/bpf-next/drivers/media/dvb-frontends/lnbh29.h`
Public header for the LNBH29 driver. It exposes the `LNBH29_DATA_COMP` configuration bit, `struct lnbh29_config`, and the Kconfig-guarded `lnbh29_attach()` prototype.

Its integration role is narrow: provide board code a way to pass initial data-register configuration and hook SEC voltage control into a frontend. Study note: compared with LNBH25, the config surface is smaller because tone handling is not configured here.

## `sources/bpf-next/drivers/media/dvb-frontends/lnbp21.c`
Shared implementation for LNBP21 and LNBH24 SEC/LNB power chips using a one-byte config register plus optional override masks. Core behavior is `lnbp21_set_voltage()`, `lnbp21_enable_high_lnb_voltage()`, `lnbp21_set_tone()`, and common helper `lnbx2x_attach()` that installs SEC callbacks on an existing frontend.

Dependencies are DVB frontend SEC hooks and raw I2C writes; integration exports both `lnbp21_attach()` and `lnbh24_attach()` with different default chip address/config values. Risks/study notes: there is no explicit chip ID readback, presence detection is just “can write OFF state”, tone control may be suppressed when `override_clear` masks `LNBH24_TEN`, and overrides are reapplied on every operation.

## `sources/bpf-next/drivers/media/dvb-frontends/lnbp21.h`
Public header for LNBP21 with bit definitions for the device control register and the Kconfig-guarded `lnbp21_attach()` prototype. Comments document the semantic meaning of each bit, including read-only fault bits and writable enable/voltage/tone/current-limit controls.

Its integration role is shared SEC power/tone support for satellite frontends. Study note: `lnbh24.h` reuses this implementation, so these bit definitions are only part of the overall shared-LNB story.

## `sources/bpf-next/drivers/media/dvb-frontends/lnbp22.c`
Driver for the LNBP22 LNB supply/control IC, again attaching SEC callbacks to an existing frontend but with a fixed four-byte config payload written to I2C address `0x08`. Main behavior is voltage and “high LNB voltage” control through `config[3]`, with attach-time presence detection via an OFF-state write.

Integration is lightweight and callback-based like the other LNB helpers. Risks/study notes: several config bytes are unexplained magic values, there is no readback/fault monitoring path, and the driver only supports voltage and LLC control, not tone.

## `sources/bpf-next/drivers/media/dvb-frontends/lnbp22.h`
Public header for the LNBP22 driver. It defines the three control bits the C file manipulates (`EN`, `VSEL`, `LLC`) and exposes the Kconfig-guarded `lnbp22_attach()` API.

Integration role is small but clear: board code can wrap a frontend with LNB power control. Study note: the header comment still mentions override semantics, but the visible implementation no longer exposes override_set/override_clear parameters.

## `sources/bpf-next/drivers/media/dvb-frontends/m88ds3103.c`
Main Montage M88DS3103/M88RS6000 DVB-S/S2 demod driver using `regmap`, firmware loading, per-chip/per-delivery-system init tables, tuner I2C muxing, TS clock/mode configuration, DiSEqC/tone/voltage control, and DVBv5 stats. The core object is `struct m88ds3103_dev`; important helpers are `m88ds3103_update_bits()`, firmware/warm-state init, `m88ds3103_set_frontend()`, `m88ds3103_read_status()`, and the `m88ds3103b_dt_*()` accessors for the internal clock/tuner-side device on B/C variants.

Integration is both legacy attach (`m88ds3103_attach()`) and native `i2c_driver` probe; probe creates a tuner-facing `i2c_mux_core`, exposes callbacks through platform data, and adapts behavior across chip IDs/types (`3103`, `3103B`, `3103C`, `RS6000`). Risks/study notes: code complexity is high with many chip-specific branches and magic registers, firmware is mandatory for cold chips, some write/read sequences ignore helper return values, and DS3103C reuses the same init table for DVB-S and DVB-S2 in the visible code, which is worth validating.

## `sources/bpf-next/drivers/media/dvb-frontends/m88ds3103.h`
Public interface for the Montage demod driver. It defines TS mode and clock-output enums, `struct m88ds3103_platform_data` for I2C-driver binding, `struct m88ds3103_config` for legacy attach users, and exported APIs `m88ds3103_attach()` plus `m88ds3103_get_agc_pwm()`.

Integration role is twofold: new users bind through I2C/platform data, while older media drivers can still create the device with the attach wrapper and retrieve the tuner I2C adapter. Study note: comments explicitly discourage adding new attach users, signaling that the legacy wrapper is compatibility-only.

## `sources/bpf-next/drivers/media/dvb-frontends/m88ds3103_priv.h`
Private definitions for the Montage driver: firmware names, chip IDs/types, `struct m88ds3103_dev`, `struct m88ds3103_reg_val`, and the static register-value init tables for different chips and delivery systems. It also pulls in `int_log`, `firmware`, `i2c-mux`, `regmap`, and `math64`, matching the main driver’s implementation strategy.

Its integration role is substantial because the init tables are the behavioral baseline used during tuning and chip init. Study note: `m88ds3103c_dvbs_init_reg_vals` is the only DS3103C table visible here, which explains why the C file uses it for both DVB-S and DVB-S2.

## `sources/bpf-next/drivers/media/dvb-frontends/m88rs2000.c`
Driver for the M88RS2000 DVB-S demodulator/tuner combo, implementing raw I2C register access, table-driven init/shutdown/reset programming, symbol-rate/carrier-offset math, FEC setup, polling-based lock acquisition, and DiSEqC/tone/voltage control. Central state is `struct m88rs2000_state`; important helpers include `m88rs2000_get_mclk()`, `m88rs2000_set_carrieroffset()`, `m88rs2000_set_symbolrate()`, and `m88rs2000_tab_set()`.

Integration is classic `attach()` returning a `dvb_frontend`, with tuner cooperation via frontend tuner callbacks and optional `set_ts_params`. Risks/study notes: there is no hardware probe in `attach()`, `m88rs2000_send_diseqc_burst()` is marked incomplete, many register writes use opaque magic values, and status detection is a single register pattern check with limited error reporting.

## `sources/bpf-next/drivers/media/dvb-frontends/m88rs2000.h`
Public header for the M88RS2000 driver. It defines `struct m88rs2000_config` (demod address, optional init table override, min delay, `set_ts_params` callback), legacy attach API, constants for crystal frequency and init-table command types, and a small enum for callback context.

Integration role is board configuration for the demod plus optional board-specific startup tables. Study note: `min_delay_ms` is part of config but the visible `get_tune_settings()` implementation derives delays from symbol rate instead of using this field directly.
