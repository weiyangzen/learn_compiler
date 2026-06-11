## `sources/bpf-next/drivers/media/tuners/mxl5005s.c`
- Purpose: full Linux DVB tuner driver for MaxLinear MXL5005S, combining vendor/Realtek register programming logic with Linux `dvb_tuner_ops` glue.
- Important symbols: `struct mxl5005s_state` is the central cached model; `TunerReg`/`TunerControl` encode register shadow state and bitfield-to-control mappings; `MXL5005_RegisterInit`, `MXL5005_ControlInit`, and `MXL5005_ControlInitCH` build static init/channel tables; `MXL5005_TunerConfig`, `MXL_IFSynthInit`, `MXL_TuneRF`, and `mxl5005s_SetRfFreqHz` implement the real tuning path.
- Dependencies/integration: depends on Linux I2C, `dvb_frontend`, and `struct mxl5005s_config`; integrates through `mxl5005s_attach()` by installing `dvb_tuner_ops`, using `fe->ops.i2c_gate_ctrl` when present, and exposing frequency/bandwidth/IF callbacks.
- Configuration model: most behavior is board-driven through `config` fields like `if_freq`, `xtal_freq`, `agc_mode`, `tracking_filter`, `AgcMasterByte`, and `qam_gain`; runtime mode selection in `mxl5005s_set_params()` maps frontend delivery systems to `MXL_ATSC`/`MXL_QAM`/`MXL_DVBT` plus 6/7/8 MHz bandwidth.
- Risks: the file is heavily table- and magic-number-driven; many status accumulators are sums of return codes rather than strict error propagation; several write paths ignore I2C failures after `mxl5005s_writeregs()` calls; arithmetic and control lookup logic assume exact supported IF/top/frequency buckets, so unsupported board configs can silently misprogram the tuner.
- Study notes: the key mental model is “shadow registers first, then emit staged I2C tables”; `MXL_ControlWrite[_Group]` mutates cached registers bitwise, `MXL_GetInitRegister`/`MXL_GetCHRegister` materialize the subset to send, and `mxl5005s_reconfigure()` plus `mxl5005s_SetRfFreqHz()` are the two externally relevant phases.

## `sources/bpf-next/drivers/media/tuners/mxl5005s.h`
- Purpose: board-facing configuration/API header for the MXL5005S driver.
- Important symbols: `struct mxl5005s_config` defines all board-specific knobs: I2C address, IF frequency, crystal frequency, AGC mode, tracking filter type, RSSI, cap select, clock/divider outputs, output load, TOP value, analog/digital mode, IF mode, optional `qam_gain`, and `AgcMasterByte`.
- Dependencies/integration: includes `<linux/i2c.h>` and `<media/dvb_frontend.h>`; exposes `mxl5005s_attach()` only when `CONFIG_MEDIA_TUNER_MXL5005S` is reachable, otherwise provides a stub that logs and returns `NULL`.
- Risks: configuration constants are numerous and mostly hardware-specific; there is little type safety beyond integer fields, so invalid combinations are possible and left for the `.c` logic to handle poorly.
- Study notes: treat this file as the ABI between board drivers and `mxl5005s.c`; most of the large tuner decision tree in the implementation is driven directly from these fields.

## `sources/bpf-next/drivers/media/tuners/mxl5007t.c`
- Purpose: Linux driver for MaxLinear MxL5007T, using compact register-pair tables instead of the larger control graph used by MXL5005S.
- Important symbols: `struct mxl5007t_state` holds shared hybrid-tuner state, copied init/rftune tables, cached IF/frequency/bandwidth, and chip ID; `init_tab`, `init_tab_cable`, and `reg_pair_rftune` are the base programming templates; `mxl5007t_calc_init_regs()` and `mxl5007t_calc_rf_tune_regs()` specialize those templates per mode/frequency.
- Dependencies/integration: uses `tuner-i2c.h` hybrid tuner helpers, Linux `LIST_HEAD`/`mutex`, and `dvb_frontend`; `mxl5007t_attach()` supports shared tuner instances, detects chip revision via register `0xd9`, resets the tuner, configures loop-through, and installs `dvb_tuner_ops`.
- Configuration/runtime behavior: mode selection maps delivery systems to `MxL_MODE_ATSC`/`DVBT`/`CABLE`; IF and xtal enumerations from the header are translated into register bitfields; tuning is a two-step sequence of `mxl5007t_tuner_init()` then `mxl5007t_tuner_rf_tune()`.
- Risks: all tuning behavior depends on encoded tables and bitfield mappings; bandwidth support is explicit and rejects unknown values; cable mode uses a separate table merge path, so subtle config mistakes can diverge between cable and terrestrial; attach-time shared-instance behavior means lifecycle bugs can affect multiple frontends.
- Study notes: this driver is much easier to follow than `mxl5005s.c`: clone base tables, patch selected bits, write them sequentially, then cache the requested frontend settings.

## `sources/bpf-next/drivers/media/tuners/mxl5007t.h`
- Purpose: public configuration/types header for the MxL5007T driver.
- Important symbols: enums for IF frequencies, xtal frequencies, and clock-output amplitudes; `struct mxl5007t_config` carries output level, clock amplitude, xtal/IF choices, IF inversion, loop-through enable, and clock-out enable.
- Dependencies/integration: exports `mxl5007t_attach()` behind `CONFIG_MEDIA_TUNER_MXL5007T` gating; consumed directly by `mxl5007t_calc_init_regs()`.
- Risks: the interface is compact but strongly encoded; callers must choose enum values rather than raw Hz, so board support must already know the exact supported hardware settings.
- Study notes: the header mirrors the implementation structure closely: every config field maps to a specific register patch in `mxl5007t.c`.

## `sources/bpf-next/drivers/media/tuners/qm1d1b0004.c`
- Purpose: Sharp QM1D1B0004 satellite tuner driver, implemented as a lightweight I2C client with minimal ops because the datasheet is unavailable.
- Important symbols: `struct qm1d1b0004_state` caches config and `i2c_client`; `cb_maps` plus `lookup_cb()` choose band/control bytes from frequency ranges; `qm1d1b0004_set_params()` performs a four-step tuning sequence with PLL divisor calculation, TM toggle, LPF programming, and final status read.
- Dependencies/integration: integrates as an `i2c_driver`, not via an attach helper; `probe()` expects `platform_data` containing `struct qm1d1b0004_config` and a `dvb_frontend *`, then installs `dvb_tuner_ops` directly into that frontend.
- Configuration/runtime behavior: LPF can be fixed by config or derived from symbol rate; `half_step` changes PLL step from 1 MHz-equivalent to 500 kHz-equivalent logic in the divider path.
- Risks: the file explicitly admits incomplete hardware knowledge; tuning comments note inconsistencies with the inferred interface; there is no lock handling or rich error recovery; status/PLL lock verification is effectively “read one byte and ignore contents”.
- Study notes: this is a good example of a pragmatic board-specific tuner shim: frequency→control-byte lookup, a small write sequence, and almost no abstraction beyond the frontend ops.

## `sources/bpf-next/drivers/media/tuners/qm1d1b0004.h`
- Purpose: configuration header for QM1D1B0004.
- Important symbols: `struct qm1d1b0004_config` contains the target frontend pointer, LPF frequency in kHz, and `half_step`; default sentinel macros are `QM1D1B0004_CFG_PLL_DFLT` and `QM1D1B0004_CFG_LPF_DFLT`.
- Dependencies/integration: consumed by the I2C `probe()` path in `qm1d1b0004.c`; no attach stub because the tuner is instantiated as an I2C device.
- Risks: very small API surface, but the inclusion of a raw frontend pointer in platform data tightly couples board setup to tuner probe order.
- Study notes: the header confirms the driver’s intended usage model: platform glue pre-binds a frontend and only exposes a few optional tuning parameters.

## `sources/bpf-next/drivers/media/tuners/qm1d1c0042.c`
- Purpose: Sharp QM1D1C0042 8PSK tuner driver with register-cache-based init/tune logic and limited configurability due to scarce chip documentation.
- Important symbols: `struct qm1d1c0042_state` holds config, I2C client, and a 0x20-byte register shadow; `reg_initval` contains two alternative init images chosen by chip ID read from register `0x00`; `qm1d1c0042_set_params()` computes divider, fractional synthesizer (`sd`), LPF/search mode settings, and timing delays.
- Dependencies/integration: Linux I2C client driver model; probe consumes platform data with `struct qm1d1c0042_config` and frontend pointer, then installs `dvb_tuner_ops`.
- Configuration/runtime behavior: supports toggling LPF and fast-search behavior, along with configurable wait times; `qm1d1c0042_set_config()` deliberately ignores xtal changes and warns, resetting that field to a baked default.
- Risks: heavy reliance on magic register defaults and undocumented timing; a global `reg_index` is file-static rather than per-device; several code paths assume PT3-specific firmware preconfiguration; no explicit concurrency protection exists around the register cache.
- Study notes: the critical flow is `init` choosing one of two register tables, `wakeup`/search-mode setup, then `set_params` calculating synthesizer values from kHz-based config and cached register masks.

## `sources/bpf-next/drivers/media/tuners/qm1d1c0042.h`
- Purpose: configuration header for QM1D1C0042.
- Important symbols: `struct qm1d1c0042_config` contains frontend pointer, xtal frequency placeholder, LPF enable, fast-search enable, and three wait-time knobs; `QM1D1C0042_CFG_XTAL_DFLT` and `QM1D1C0042_CFG_WAIT_DFLT` are default sentinels.
- Dependencies/integration: passed through I2C `platform_data` into probe-time configuration.
- Risks: comments and implementation disagree on how configurable xtal really is; callers may expect `xtal_freq` to matter even though the `.c` file warns and ignores changes.
- Study notes: this header is intentionally narrow and mostly exposes timing/search policy rather than true hardware description.

## `sources/bpf-next/drivers/media/tuners/qt1010.c`
- Purpose: Quantek QT1010 silicon tuner driver using long scripted I2C sequences for init and frequency setting.
- Important symbols: `qt1010_readreg()`/`qt1010_writereg()` are the raw bus primitives; `qt1010_set_params()` builds a 48-step mixed read/write script in `rd[]` from the requested frequency; `qt1010_init()` runs another scripted startup sequence plus measurement helpers `qt1010_init_meas1()` and `qt1010_init_meas2()` to discover board-specific initial register values.
- Dependencies/integration: depends on `qt1010_priv.h` for constants, op enums, and private state; integrates through `qt1010_attach()` by probing a presumed ID register (`0x29 == 0x39`), then installing `dvb_tuner_ops`.
- Configuration/runtime behavior: only board config is I2C address; IF is hardcoded to 36.125 MHz in `get_if_frequency`; tuning quantizes to `QT1010_STEP` with a large `QT1010_OFFSET`, and multiple script entries are derived from 32 MHz and 4 MHz modulus calculations.
- Risks: many comments mark register calculations as unknown or TODO; chip detection is explicitly “probably not correct”; init and tune are opaque imperative scripts whose correctness depends on undocumented read side effects; error paths can leave the I2C gate open in attach failure cases before returning `NULL`.
- Study notes: the best way to read this file is as a reverse-engineered transaction program, not as a clean model of the chip; the most meaningful state is cached in `qt1010_priv` rather than in symbolic register abstractions.

## `sources/bpf-next/drivers/media/tuners/qt1010.h`
- Purpose: public attach/config header for QT1010.
- Important symbols: `struct qt1010_config` contains only `i2c_address`; `qt1010_attach()` is exported behind `CONFIG_MEDIA_TUNER_QT1010`.
- Dependencies/integration: used by board drivers to instantiate the tuner against a `dvb_frontend` and `i2c_adapter`.
- Risks: minimal config surface means all board quirks must be encoded inside the driver or in unseen surrounding glue.
- Study notes: this header confirms the implementation’s philosophy: probe by I2C, then use fixed reverse-engineered logic with almost no caller customization.

## `sources/bpf-next/drivers/media/tuners/qt1010_priv.h`
- Purpose: private constants and state definition for QT1010.
- Important symbols: register comment block documents inferred meanings; frequency constants `QT1010_STEP`, `QT1010_MIN_FREQ`, `QT1010_MAX_FREQ`, and `QT1010_OFFSET`; op codes `QT1010_WR`, `QT1010_RD`, `QT1010_M1`; `qt1010_i2c_oper_t`; `struct qt1010_priv` with cached init-derived register values and current frequency.
- Dependencies/integration: shared only by `qt1010.c`; the init/tune scripts use these constants extensively.
- Risks: much of the register map is explicitly uncertain, so any future modification needs empirical validation.
- Study notes: this file is the decoder ring for the otherwise cryptic script arrays in `qt1010.c`.

## `sources/bpf-next/drivers/media/tuners/r820t.c`
- Purpose: full-featured Rafael Micro R820T-family tuner driver supporting multiple chip variants, digital and analog modes, calibration, PLL programming, mux/filter setup, and signal-strength estimation.
- Important symbols: `struct r820t_priv` stores shadow registers, I2C buffer, calibration state, IMR data, current frontend mode, and hybrid-instance bookkeeping; `freq_ranges` drives RF mux/TF/xtal-cap decisions by MHz range; `r820t_set_mux()`, `r820t_set_pll()`, `r820t_set_tv_standard()`, and `r820t_sysfreq_sel()` form the main tuning path; the large IMR/xtal helpers implement one-time calibration.
- Dependencies/integration: uses `tuner-i2c.h` helpers and hybrid tuner state sharing, `dvb_frontend`, V4L2 analog standards, and Linux mutex/list infrastructure; `r820t_attach()` can reuse existing state for shared tuners and installs `dvb_tuner_ops`.
- Configuration/runtime behavior: board config from `struct r820t_config` controls I2C address, xtal, chip type, max I2C burst size, diplexer use, and predetect use; runtime path supports both `set_params` for digital delivery systems and `set_analog_params` for analog TV.
- Risks: very stateful and calibration-heavy; behavior depends on numerous magic tables and variant-specific heuristics; `no_imr_cal` module parameter can intentionally skip calibration, changing RF behavior; some masks/comments suggest uncertainty carried over from original reverse-engineering; the shared-instance model increases lifecycle complexity.
- Study notes: separate the file into layers when studying it: shadowed I2C access, PLL/mux math, standard-specific filter setup, IMR/xtal calibration, then frontend glue. `generic_set_freq()` is the shortest end-to-end view of the normal tune flow.

## `sources/bpf-next/drivers/media/tuners/r820t.h`
- Purpose: public configuration/attach header for the R820T family driver.
- Important symbols: `enum r820t_chip` identifies supported Rafael variants; `struct r820t_config` provides I2C address, xtal rate, chip kind, I2C burst limit, and two board-routing booleans.
- Dependencies/integration: exposes `r820t_attach()` behind `CONFIG_MEDIA_TUNER_R820T`; consumed directly by `r820t_attach()` and many chip-variant branches in `r820t.c`.
- Risks: callers must supply the correct chip enum and xtal, or the calibration and PLL logic in the implementation will follow the wrong path.
- Study notes: this header is small, but each field materially changes the low-level tuning algorithm, especially `rafael_chip`, `xtal`, and `max_i2c_msg_len`.
