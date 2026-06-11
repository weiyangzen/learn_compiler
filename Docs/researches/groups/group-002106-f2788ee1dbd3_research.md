## `sources/bpf-next/drivers/media/dvb-frontends/Kconfig`
- Purpose: top-level Kconfig menu for DVB frontend drivers under `MEDIA_DIGITAL_TV_SUPPORT`, grouping demods, tuners, SEC controllers, CI controllers, and a dummy test frontend.
- Important configuration patterns: almost every symbol is `tristate`, depends on `DVB_CORE` plus bus/features like `I2C`, `I2C_MUX`, `VIDEO_DEV`, `USB`, `MEDIA_SDR_SUPPORT`; many default to `m` when `!MEDIA_SUBDRV_AUTOSELECT`.
- Dependency wiring: some entries `select REGMAP_I2C`, `REGMAP`, `VIDEOBUF2_VMALLOC`, `FW_LOADER`, or helper symbols like `DVB_AU8522`; nested `source` includes pull in subdirectories (`cxd2880`, `drx39xyj`).
- Integration role: this file defines the build-time surface that the `Makefile` consumes via `CONFIG_DVB_*` names; comments also encode firmware/runtime expectations for several drivers.
- Risks: several help texts document mandatory external firmware, but Kconfig does not enforce presence; some hidden helper configs (`DVB_AS102_FE`, `DVB_GP8PSK_FE`) are auto-derived and easy to miss during dependency tracing.
- Study notes: treat this as the authoritative map from feature name to object/module symbol and kernel prerequisites.

## `sources/bpf-next/drivers/media/dvb-frontends/Makefile`
- Purpose: maps `CONFIG_DVB_*` symbols to built objects/subdirectories for the DVB frontend driver set.
- Important symbols: composite modules use `*-objs` (`cxd2820r`, `drxd`, `drxk`, `stb0899`, `stv0900`); everything else is mostly one-object-per-config.
- Dependency/build details: global `ccflags-y` adds tuner include path; `CONFIG_DVB_RTL2832_SDR` conditionally adds USB frontend headers because that driver reaches into USB PM internals.
- Integration role: direct build counterpart to Kconfig. The “alphabetically sorted by Kconfig name” comment is maintenance-critical for diffs/review.
- Risks: non-obvious cross-directory coupling via include paths and subdir objects (`cxd2880/`, `drx39xyj/`) can hide ABI/build breakage if symbols move.
- Study notes: use this file to confirm exact object names and whether a Kconfig symbol yields a monolithic object, multi-object module, or subdirectory build.

## `sources/bpf-next/drivers/media/dvb-frontends/a8293.c`
- Purpose: I2C SEC/LNB voltage controller driver for Allegro A8293; it overrides `dvb_frontend.ops.set_voltage`.
- Important symbols: `struct a8293_dev`, `a8293_set_voltage_slew()`, `a8293_set_voltage_noslew()`, `a8293_probe()`. `A8293_FLAG_ODT` is always ORed into voltage writes.
- Dependencies: kernel I2C core, DVB frontend API, platform data from `a8293.h`; uses direct `i2c_master_send/recv` rather than regmap.
- Integration role: attaches to an existing frontend supplied through platform data, stores itself in `fe->sec_priv`, and becomes the SEC voltage implementation for satellite hardware.
- Risks: `a8293_set_voltage()` ignores return values from the helper paths and always returns `0`; upward error propagation is lost. Register sequencing is stateful via cached `dev->reg[]`, so desync after failed writes is possible.
- Study notes: the slew path implements conservative upward voltage stepping using lookup tables and `usleep_range`, specifically to avoid input undervoltage.

## `sources/bpf-next/drivers/media/dvb-frontends/a8293.h`
- Purpose: public attach/config header for the A8293 SEC driver.
- Important symbols: `struct a8293_platform_data` with `dvb_frontend` pointer and `volt_slew_nanos_per_mv`.
- Dependencies: includes `<media/dvb_frontend.h>` and relies on board/platform code passing `client->dev.platform_data`.
- Integration role: the only visible contract between parent device code and `a8293.c`.
- Risks: platform-data-based API is legacy and easy to misuse; no validation contract is expressed beyond comments.
- Study notes: voltage slew is optional runtime policy rather than hardware detection.

## `sources/bpf-next/drivers/media/dvb-frontends/af9013.c`
- Purpose: DVB-T demodulator driver for Afatech AF9013, including firmware download, regmap transport, GPIO setup, tuner-facing I2C mux, PID filtering, tuning, and signal/stat reporting.
- Important symbols: `struct af9013_state`; core ops `af9013_init/sleep/set_frontend/get_frontend/read_status`; custom regmap bus `af9013_regmap_write/read`; firmware loader `af9013_download_firmware`; mux callbacks `af9013_select/deselect`.
- Dependencies: platform data from `af9013.h`, large register tables from `af9013_priv.h`, kernel regmap, firmware loader, I2C mux, DVB frontend/tuner ops. It also depends heavily on tuner callbacks (`set_params`, `get_if_frequency`).
- Integration role: creates the frontend object, publishes callback hooks back into platform data (`get_dvb_frontend`, `get_i2c_adapter`, PID filter ops), and exposes a child I2C adapter for the tuner behind the demod.
- Risks: custom regmap protocol is unusual and encodes lock state in a fake reg bit 16; that is fragile and worth auditing around concurrent access. `set_frontend()` and status/stat logic cache aggressively by jiffies, so stale readings are expected by design. Firmware presence is mandatory in non-USB TS mode.
- Study notes: this driver mixes DVBv3 compatibility fields (`read_snr`, `read_ber`, etc.) with DVBv5 stats in `dtv_property_cache`; the signal/CNR formulas are implemented explicitly from raw demod counters.

## `sources/bpf-next/drivers/media/dvb-frontends/af9013.h`
- Purpose: public config header for AF9013 platform integration.
- Important symbols: `struct af9013_platform_data`, tuner ID constants, TS mode constants, GPIO bit definitions, and callback slots returned by the demod driver.
- Dependencies: includes `<linux/dvb/frontend.h>` and references `struct i2c_client`/`struct i2c_adapter` in callback types.
- Integration role: board/bridge drivers fill clock/tuner/IF/GPIO/API version input fields, then `af9013.c` fills callback outputs once probe succeeds.
- Risks: bidirectional mutation of the same platform-data struct is easy to overlook; callback fields are outputs, not inputs.
- Study notes: tuner constants are central because `af9013_priv.h` selects different init tables from them.

## `sources/bpf-next/drivers/media/dvb-frontends/af9013_priv.h`
- Purpose: AF9013 private tables and constants: firmware name, register/mask/value table types, coefficient LUTs, demod init sequence, and tuner-specific init sequences.
- Important symbols: `AF9013_FIRMWARE`, `struct af9013_reg_mask_val`, `struct af9013_coeff`, `coeff_lut[]`, `demod_init_tab[]`, and many `tuner_init_tab_*[]`.
- Dependencies: kernel math/log helpers, regmap, firmware, I2C mux, public `af9013.h`.
- Integration role: data backbone for `af9013_init()` and bandwidth coefficient programming in `af9013_set_frontend()`.
- Risks: these tables are opaque hardware magic; accidental edits are high-risk and difficult to validate without hardware. Some tuner init tables also preload AGC calibration values consumed later by signal-strength estimation.
- Study notes: when tracing tuner behavior, start from `state->tuner` selection in `af9013_init()` and then cross-reference the chosen table here.

## `sources/bpf-next/drivers/media/dvb-frontends/af9033.c`
- Purpose: DVB-T demodulator driver for Afatech AF9033 / integrated IT9135 variants, with regmap-based init, tuning, stats, PID filtering, I2C gate control, and frontend creation.
- Important symbols: `struct af9033_dev`; `af9033_init/sleep/set_frontend/get_frontend/read_status`; helper `af9033_wr_reg_val_tab()`; frontend ops `af9033_ops`.
- Dependencies: public config from `af9033.h`, large tables/LUTs from `af9033_priv.h`, regmap, DVB tuner callbacks. Variant handling is driven mostly by `cfg.tuner`.
- Integration role: parent code passes `struct af9033_config`; probe returns a frontend through `*cfg->fe`, optional PID filter ops through `cfg->ops`, and the regmap through `cfg->regmap` for integrated tuner code.
- Risks: probe currently hard-rejects any clock except `12000000` even though headers/tables list more supported clocks. `set_frontend()` ignores tuner `set_params()` return value. Stats are cumulative and mixed across old/new DVB APIs; callers must understand semantics.
- Study notes: variant split is mostly “AF9035 external tuner” vs “IT9135 integrated tuner”, affecting firmware version registers, init tables, and signal-strength math.

## `sources/bpf-next/drivers/media/dvb-frontends/af9033.h`
- Purpose: public configuration and callback contract for AF9033-family demods.
- Important symbols: `struct af9033_config`, tuner IDs, ADC multiplier constants, TS mode constants, `struct af9033_ops`.
- Dependencies: expects DVB frontend and regmap types from includers; this header itself is lightweight.
- Integration role: input fields drive probe/init; output fields return frontend/regmap and optional PID filter hooks to the parent driver.
- Risks: documented clock list is broader than what `af9033.c` currently accepts, so header comments overstate runtime support visible in this subset.
- Study notes: `ts_mode` is a 2-bit bitfield, so callers should avoid assuming plain `u8` storage semantics in packed/copy-heavy contexts.

## `sources/bpf-next/drivers/media/dvb-frontends/af9033_priv.h`
- Purpose: private data tables for AF9033/IT9135: clock-to-ADC LUT, bandwidth coefficients, OFSM init sequences, tuner init sequences, and a NorDig power reference table.
- Important symbols: `clock_adc_lut[]`, `coeff_lut[]`, `ofsm_init*[]`, `tuner_init_*[]`, `power_reference[][]`.
- Dependencies: kernel math/log helpers, regmap, public `af9033.h`.
- Integration role: feeds `af9033_init()` and `af9033_set_frontend()` with nearly all hardware programming data and signal-strength normalization.
- Risks: like AF9013, this is register-magic territory; table edits are high-impact. The presence of many IT9135-specific sequences means tuner ID mismatches will misprogram the chip badly.
- Study notes: if studying lock/performance problems, correlate chosen tuner init table plus `clock_adc_lut` entry before touching algorithmic code.

## `sources/bpf-next/drivers/media/dvb-frontends/as102_fe.c`
- Purpose: thin DVB-T frontend adapter for Abilis AS102 hardware, delegating almost all device actions to an injected `as102_fe_ops` backend.
- Important symbols: `struct as102_state`, `as102_fe_set_frontend/get_frontend/read_status`, `as102_attach()`, `as102_fe_get_code_rate()`.
- Dependencies: public ABI/types from `as102_fe.h` and `as102_fe_types.h`, DVB frontend core. No direct I2C/register access is implemented here.
- Integration role: wraps backend command hooks into standard `dvb_frontend_ops`, caches basic signal/BER/stat info, and exports `as102_attach()` for parent drivers.
- Risks: `read_signal_strength()` formula looks suspiciously oversized and lacks obvious normalization/clamping; status mapping sets `*status = TUNE_STATUS_NOT_TUNED` in the default branch even though that is not an `fe_status` bitmask. Those are worth verifying.
- Study notes: hierarchy handling in `set_frontend()` explicitly special-cases HP/LP selection when one code rate is `FEC_NONE`.

## `sources/bpf-next/drivers/media/dvb-frontends/as102_fe.h`
- Purpose: backend interface header for the AS102 frontend wrapper.
- Important symbols: `struct as102_fe_ops` and `as102_attach()`.
- Dependencies: includes `as102_fe_types.h`.
- Integration role: parent transport/device drivers implement these callbacks so `as102_fe.c` can present a DVB frontend without knowing command transport details.
- Risks: no attach-time capability negotiation; missing callbacks would fail later at runtime.
- Study notes: this is intentionally minimal and separates protocol transport from DVB frontend glue.

## `sources/bpf-next/drivers/media/dvb-frontends/as102_fe_types.h`
- Purpose: protocol/ABI type header for AS10x tuning, TPS, status, stats, filters, and register access payloads.
- Important symbols: enum-like macro values for bandwidth/modulation/FEC/guard/transmission/tune-state, plus packed structs such as `as10x_tune_args`, `as10x_tune_status`, `as10x_demod_stats`.
- Dependencies: none beyond standard integer types.
- Integration role: shared wire-format vocabulary between `as102_fe.c` and whatever backend implements `as102_fe_ops`.
- Risks: all enums are macros and all structs are `__packed`, so any transport/backend code must respect exact layout and endianness expectations.
- Study notes: this file is the best source for interpreting backend command semantics; `TUNE_STATUS_*` values are especially important for status translation.

## `sources/bpf-next/drivers/media/dvb-frontends/ascot2e.c`
- Purpose: Sony ASCOT2E terrestrial/cable tuner driver implementing `dvb_tuner_ops` for DVB-T/T2/C.
- Important symbols: `struct ascot2e_priv`, `ascot2e_band_sett ascot2e_sett[]`, power-state helpers, `ascot2e_get_tv_system()`, `ascot2e_set_params()`, `ascot2e_attach()`.
- Dependencies: public config from `ascot2e.h`, Linux I2C/DVB APIs, optional frontend `i2c_gate_ctrl`, plus an optional parent callback `set_tuner_callback`.
- Integration role: attaches onto an existing frontend and fills `fe->ops.tuner_ops`; tuning logic chooses register templates from delivery system and bandwidth.
- Risks: many I2C helper calls in init/tune ignore return codes, so failures may silently continue. `xtal_freq_mhz` exists in config but visible code hardcodes 16 MHz startup values instead of using it.
- Study notes: the large `ascot2e_sett[]` table is the core per-standard tuning policy; `set_params()` writes a long register burst derived from it and rounds frequency to 25 kHz.

## `sources/bpf-next/drivers/media/dvb-frontends/ascot2e.h`
- Purpose: public attach/config header for ASCOT2E.
- Important symbols: `struct ascot2e_config`, `ascot2e_attach()`, stubbed-out inline attach when Kconfig disables the driver.
- Dependencies: DVB frontend and I2C headers.
- Integration role: parent demod/board code passes I2C address, xtal frequency, and optional active-tuner callback.
- Risks: header documents `xtal_freq_mhz`, but visible implementation does not honor it.
- Study notes: the attach API mutates an already-existing frontend rather than returning a new standalone frontend.

## `sources/bpf-next/drivers/media/dvb-frontends/atbm8830.c`
- Purpose: demodulator driver for AltoBeam ATBM8830/8831 DMB-TH / DTMB receivers.
- Important symbols: low-level register I/O helpers, `set_osc_freq()`, `set_if_freq()`, `set_static_channel_mode()`, `set_ts_config()`, `atbm8830_init()`, `atbm8830_set_fe()`, `atbm8830_attach()`.
- Dependencies: public config from `atbm8830.h`, register definitions/state from `atbm8830_priv.h`, Linux I2C, DVB frontend API.
- Integration role: creates a standalone frontend, initializes demod registers, optionally drives an attached tuner through frontend tuner ops, and exposes an I2C gate to downstream tuner code.
- Risks: many helper calls ignore return values; tune path polls lock with fixed `mdelay(100)` loops and no error handling. Several reporting paths are placeholders (`read_snr`, `read_ucblocks`, mostly synthetic `get_frontend` values).
- Study notes: this driver is more register-script-like than algorithmic; the attach path initializes immediately and opens the I2C gate before returning.

## `sources/bpf-next/drivers/media/dvb-frontends/atbm8830.h`
- Purpose: public attach/config header for the ATBM8830/8831 demod driver.
- Important symbols: `struct atbm8830_config`, product IDs, `atbm8830_attach()`, disabled-driver inline stub.
- Dependencies: DVB frontend and I2C headers.
- Integration role: caller specifies demod address, TS mode, oscillator/IF frequency, zero-IF swap, and AGC tuning parameters.
- Risks: configuration fields are all raw integers/macros; there is little guardrail on invalid combinations.
- Study notes: oscillator and IF frequencies are expressed in kHz, matching the arithmetic in `atbm8830.c`.

## `sources/bpf-next/drivers/media/dvb-frontends/atbm8830_priv.h`
- Purpose: private state struct and ATBM8830 register map constants.
- Important symbols: `struct atbm_state`, `REG_*` definitions for demod run/reset, TS, IF/oscillator, AGC, status, and error counters.
- Dependencies: relies on visible `atbm8830_config` and DVB frontend types through includers.
- Integration role: centralizes the register addresses used throughout `atbm8830.c`.
- Risks: this file encodes hardware ABI directly; wrong register edits are catastrophic and hard to detect in code review alone.
- Study notes: multi-byte register comments clearly mark little-endian fields, which matters for readback and write sequencing.

## `sources/bpf-next/drivers/media/dvb-frontends/au8522.h`
- Purpose: public configuration header for the AU8522 hybrid demod/decoder family.
- Important symbols: `enum au8522_if_freq`, `struct au8522_led_config`, `struct au8522_config`, attach prototype, analog video/audio input enums.
- Dependencies: DVB frontend API.
- Integration role: supplies demod address, lock policy, LED behavior config, and per-mode IF selections to digital attach code; also exposes analog routing enums used by decoder code.
- Risks: LED config is fairly low-level GPIO programming and easy to misconfigure; this header alone does not constrain array contents or register semantics.
- Study notes: `AU8522_TUNERLOCKING` vs `AU8522_DEMODLOCKING` suggests lock reporting policy is delegated to board drivers.

## `sources/bpf-next/drivers/media/dvb-frontends/au8522_common.c`
- Purpose: shared digital-side utilities for AU8522: raw register I/O, I2C gate control, hybrid-instance lifetime management, LED control, and basic power-mode transitions.
- Important symbols: `au8522_writereg/readreg`, `au8522_i2c_gate_ctrl`, `au8522_get_state/release_state`, `au8522_led_ctrl`, `au8522_init`, `au8522_sleep`.
- Dependencies: Linux I2C, DVB frontend, and an unseen `au8522_priv.h` defining `struct au8522_state`, mode enums, and hybrid-tuner helpers/macros. Notes here are limited to visible usage.
- Integration role: common layer shared by AU8522 digital and analog/V4L2 pieces; it manages the shared chip instance across multiple logical users.
- Risks: register helpers print on transfer mismatch but return `-1`/raw values inconsistently; shared hybrid instance logic means mode transitions can race conceptually between analog and digital users if higher layers are careless.
- Study notes: the code explicitly treats analog and digital users as multiplexed clients of one chip, which is the key architecture point for this family.

## `sources/bpf-next/drivers/media/dvb-frontends/au8522_decoder.c`
- Purpose: analog video-decoder/V4L2 subdevice side of the AU8522, including CVBS/S-Video routing, decoder register presets, audio setup, V4L2 controls, and subdevice probe/remove.
- Important symbols: large preset tables `filter_coef[]` and `lpfilter_coef[]`; mode setup helpers `au8522_setup_cvbs_mode`, `au8522_setup_svideo_mode`, `set_audio_input`; V4L2 ops `s_stream`, `s_video_routing`, `s_audio_routing`, `s_std`, `g_tuner`.
- Dependencies: V4L2 subdev/control framework, Linux I2C/delay, public `au8522.h`, and unseen `au8522_priv.h` for register constants/state layout.
- Integration role: binds as an I2C V4L2 subdevice, shares the AU8522 chip state with digital code, and switches the shared hardware into analog decoder mode when streaming starts.
- Risks: heavy reliance on magic register tables with sparse rationale; some comments admit uncertainty or Windows-derived behavior. The probe path hardcodes `state->config.demod_address = 0x8e >> 1`, which may override caller expectations.
- Study notes: this file is primarily register programming policy rather than reusable logic; when tracing behavior, separate video-input routing, decoder defaults, and audio-input setup because they are staged independently.
