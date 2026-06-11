## `sources/bpf-next/drivers/media/dvb-frontends/rtl2832.c`
- Purpose: main DVB-T demodulator driver for Realtek RTL2832, exposing a `dvb_frontend`, tuner-side I2C mux, optional slave TS mode, and hardware PID filtering.
- Important symbols/config:
  - `registers[]` maps symbolic `DVBT_*` fields to packed register bit ranges.
  - `rtl2832_rd_demod_reg()` / `rtl2832_wr_demod_reg()` implement bitfield read-modify-write on top of `regmap`.
  - `rtl2832_init()` applies common init values, then tuner-specific init tables selected from `dev->pdata->tuner`.
  - `rtl2832_set_frontend()` programs tuner, IF, bandwidth filter coefficients, resample ratio, frequency offset ratio, then soft-resets the demod.
  - `rtl2832_read_status()` populates DVBv5 stats from FSM stage, AGC, EVM, and BER registers.
  - `rtl2832_probe()` builds `regmap`, an `i2c_mux_core`, frontend ops, and returns callbacks through platform data.
- Dependencies/integration:
  - Depends on `rtl2832_priv.h` tables and enums, Linux `regmap`, `i2c-mux`, and DVB frontend APIs.
  - Integrates with tuner drivers via `fe->ops.tuner_ops.*` and with parent glue through `rtl2832_platform_data`.
- Risks:
  - Raw register programming is highly magic-number driven; correctness depends on datasheet parity and tuner-specific tables.
  - PID filter state is only a 32-bit bitmap plus register writes; there is no readback/verification.
  - `rtl2832_slave_ts_ctrl()` mixes direct register writes and bitfield helpers, so mode transitions are easy to regress.
- Study notes:
  - Read this together with `rtl2832_priv.h`; most behavior is table-driven.
  - The driver separates three planes cleanly: demod bitfield access, frontend operations, and mux/TS plumbing.

## `sources/bpf-next/drivers/media/dvb-frontends/rtl2832.h`
- Purpose: public platform-data contract for boards instantiating the RTL2832 demod driver.
- Important symbols/config:
  - `struct rtl2832_platform_data` carries `clk`, `tuner`, callback hooks, and a private `regmap`.
  - Tuner IDs (`RTL2832_TUNER_*`) must stay synchronized with the USB interface driver per comment.
- Dependencies/integration:
  - Used by board or bridge code to retrieve the frontend and tuner-side I2C adapter after probe.
  - Exposes optional control hooks for slave TS and PID filtering.
- Risks:
  - Platform-data ABI is callback-heavy; consumers must populate and retain valid storage lifetime.
  - The `regmap` field is marked private but still exposed in the struct, so cross-driver coupling is intentional.
- Study notes:
  - This header is the handoff surface between the demod core and outer transport/USB glue.

## `sources/bpf-next/drivers/media/dvb-frontends/rtl2832_priv.h`
- Purpose: private RTL2832 internals: device state, register-field enum/table types, and tuner-specific initialization tables.
- Important symbols/config:
  - `struct rtl2832_dev` holds runtime state: regmap, mux, frontend, BER counters, delayed I2C-gate work, PID bitmap.
  - `enum DVBT_REG_BIT_NAME` is the symbolic namespace consumed by `rtl2832.c`’s `registers[]`.
  - `rtl2832_tuner_init_*[]` tables provide tuner-specific AGC, IF, inversion, GPIO, and ADC settings.
- Dependencies/integration:
  - Included only by RTL2832 implementation files.
  - Depends on Linux `regmap`, `math64`, `bitops`, `int_log`, and public `rtl2832.h`.
- Risks:
  - Enum/table alignment is critical: `registers[]` in `rtl2832.c` assumes exact index correspondence.
  - Tuner tables encode hardware behavior as constants with almost no validation.
- Study notes:
  - This file is the real hardware description layer for RTL2832.
  - Compare tuner tables to see which knobs differ by frontend pairing.

## `sources/bpf-next/drivers/media/dvb-frontends/rtl2832_sdr.c`
- Purpose: V4L2 SDR capture driver layered on RTL2832 USB streaming, reusing the demod register map and tuner controls to expose raw I/Q data.
- Important symbols/config:
  - `rtl2832_sdr_dev` combines V4L2/VB2 state, URB pools, buffer queues, tuner/ADC frequencies, and controls.
  - `formats[]` supports native `V4L2_SDR_FMT_CU8` plus optional emulated `CU16LE`.
  - `rtl2832_sdr_set_adc()` reprograms demod registers into SDR mode, sets IF path, sample rate, low-pass filter, FSM, PID filter, and tuner-specific RF settings.
  - URB path: `rtl2832_sdr_alloc_stream_bufs()`, `rtl2832_sdr_alloc_urbs()`, `rtl2832_sdr_submit_urbs()`, `rtl2832_sdr_urb_complete()`.
  - V4L2 entry points cover tuner/frequency enumeration, format negotiation, and streaming lifecycle.
- Dependencies/integration:
  - Depends on `rtl2832_sdr_platform_data`, `dvb_usb_device`, tuner `v4l2_subdev` hooks, VB2, USB core, and shared demod `regmap`.
  - It is a platform driver rather than direct I2C/USB demod driver.
- Risks:
  - In `rtl2832_sdr_set_adc()`, many tuner-specific `regmap_write()` calls overwrite `ret` without checking intermediate failures; only the last failure in a block is surfaced.
  - Streaming path assumes URB resubmission succeeds in completion handler and does not handle submit errors there.
  - `dev->udev` disconnection handling is lock-sensitive and spread across queueing and removal paths.
- Study notes:
  - This file is effectively an SDR-mode personality for RTL2832, not just a thin wrapper.
  - The SDR path bypasses normal DVB demod usage and programs the chip into ADC/raw-stream mode.

## `sources/bpf-next/drivers/media/dvb-frontends/rtl2832_sdr.h`
- Purpose: platform-data contract for the RTL2832 SDR driver.
- Important symbols/config:
  - `struct rtl2832_sdr_platform_data` provides `clk`, `tuner`, shared `regmap`, DVB frontend pointer, optional tuner `v4l2_subdev`, and owning `dvb_usb_device`.
  - Tuner IDs mirror the RTL2832 demod side, except no `SI2157` entry is exposed here.
- Dependencies/integration:
  - Consumed by the platform driver in `rtl2832_sdr.c`.
  - Bridges DVB demod/tuner control into the SDR/V4L2 world.
- Risks:
  - Shared ownership is implicit: the SDR driver assumes all referenced objects remain valid until remove.
- Study notes:
  - This header defines the SDR-side dependency injection surface.

## `sources/bpf-next/drivers/media/dvb-frontends/s5h1409.c`
- Purpose: Samsung S5H1409 ATSC/QAM-B demodulator driver with attach-style frontend creation.
- Important symbols/config:
  - `struct s5h1409_state` caches modulation, frequency, IF, QAM lock/optimization state, and config.
  - `init_tab[]` programs the demod to a default VSB baseline.
  - `s5h1409_enable_modulation()` switches between VSB and QAM register profiles and IF frequencies.
  - QAM tuning refinement is stateful via `s5h1409_set_qam_interleave_mode*()` and `s5h1409_set_qam_amhum_mode*()`.
  - SNR is mapped through lookup tables for VSB/QAM64/QAM256.
- Dependencies/integration:
  - Uses raw `i2c_transfer()` and tuner callbacks behind DVB frontend ops.
  - Public entry is `s5h1409_attach()`, so a bridge driver owns lifetime and tuner setup.
- Risks:
  - Register writes are mostly unchecked; many helper calls ignore write failures.
  - QAM optimization logic is board-conditional (`hvr1600_opt`) and partly “legacy”, so behavior is branchy and empirically tuned.
  - `read_ber()` is just uncorrected blocks, not a true bit error rate.
- Study notes:
  - The QAM optimization state machine is the most distinctive logic here.
  - Compare with `s5h1411.c` for later-generation Samsung demod structure.

## `sources/bpf-next/drivers/media/dvb-frontends/s5h1409.h`
- Purpose: public config and attach API for S5H1409.
- Important symbols/config:
  - `struct s5h1409_config` defines demod address, serial/parallel TS mode, GPIO, QAM IF, inversion, status source, MPEG timing, and HVR-1600 optimization flag.
  - `s5h1409_attach()` is conditionally exported based on Kconfig reachability.
- Dependencies/integration:
  - Consumed by bridge/board drivers instantiating the demod.
- Risks:
  - Several config fields are board-policy knobs rather than purely hardware identity; wrong values can change lock semantics.
- Study notes:
  - The header documents the operational modes that drive the branching in `s5h1409.c`.

## `sources/bpf-next/drivers/media/dvb-frontends/s5h1411.c`
- Purpose: Samsung S5H1411 ATSC/QAM-B demodulator driver, similar to S5H1409 but split across TOP/QAM I2C addresses and with explicit power-state handling.
- Important symbols/config:
  - `init_tab[]` writes both top-level and QAM-subblock registers.
  - `s5h1411_set_if_freq()` programs different IF presets into both top and QAM domains.
  - `s5h1411_enable_modulation()` switches VSB/QAM setup and uses `first_tune` to force initial reconfiguration.
  - `s5h1411_read_status()` uses different status registers for QAM and VSB and optionally merges tuner lock.
- Dependencies/integration:
  - Raw I2C driver used through `s5h1411_attach()`.
  - Depends on config from `s5h1411.h` and tuner callbacks.
- Risks:
  - Like S5H1409, write errors are usually ignored after helper calls.
  - `first_tune` is an important behavioral workaround; losing it can reintroduce first-lock problems.
  - SNR and BER are lookup/counter approximations, not physical measurements.
- Study notes:
  - The two-address register topology is the main structural difference from S5H1409.
  - This driver is more explicit about low-power handling.

## `sources/bpf-next/drivers/media/dvb-frontends/s5h1411.h`
- Purpose: public config and attach API for S5H1411.
- Important symbols/config:
  - Defines fixed I2C sub-addresses `S5H1411_I2C_TOP_ADDR` and `S5H1411_I2C_QAM_ADDR`.
  - `struct s5h1411_config` includes output mode, GPIO, MPEG timing, separate QAM/VSB IFs, inversion, and status mode.
- Dependencies/integration:
  - Used by host drivers calling `s5h1411_attach()`.
- Risks:
  - IF selection is central; supported values are encoded as symbolic constants and matched explicitly in implementation.
- Study notes:
  - This header is cleaner than the 1409 one because board-specific optimization flags are gone.

## `sources/bpf-next/drivers/media/dvb-frontends/s5h1420.c`
- Purpose: Samsung S5H1420 / PN1010 DVB-S QPSK demodulator driver with DiSEqC, LNB voltage/tone control, and an exported tuner-side I2C adapter.
- Important symbols/config:
  - `struct s5h1420_state` stores tuning state, FEC, symbol rate, PLL clock, and a `shadow[]` array used for a repeated-start workaround.
  - Raw register access is byte-oriented; `shadow[]` is used when controllers cannot do repeated-start reads.
  - Frontend control covers SEC voltage/tone, DiSEqC master/slave/burst, status, BER/UCB, and tune settings.
  - `s5h1420_set_frontend()` supports fast-tune by reusing previous symbol rate/FEC and applying only a frequency offset.
  - `s5h1420_tuner_i2c_adapter` exposes a gated tuner bus via a synthetic `i2c_adapter`.
- Dependencies/integration:
  - Uses `s5h1420_priv.h` register names and raw I2C.
  - Attaches through `s5h1420_attach()` and may be paired with a tuner via the exported adapter accessor.
- Risks:
  - Many register-level algorithms depend on precise math and undocumented hardware behaviors.
  - DiSEqC receive/transmit paths have comments indicating uncertainty about some status bits.
  - The fast-tune path assumes tuner callbacks and cached state remain coherent.
- Study notes:
  - This is the richest control-plane driver in the set: tuning, SEC, DiSEqC, and gated tuner I2C all live here.
  - The `shadow[]` repeated-start workaround is a key integration detail.

## `sources/bpf-next/drivers/media/dvb-frontends/s5h1420.h`
- Purpose: public config and attach API for S5H1420/PN1010.
- Important symbols/config:
  - `struct s5h1420_config` includes demod address, inversion behavior, repeated-start workaround, clock polarity, and serial MPEG mode.
  - Exports both `s5h1420_attach()` and `s5h1420_get_tuner_i2c_adapter()`.
- Dependencies/integration:
  - Host drivers use this to instantiate the demod and optionally attach a tuner to the provided side bus.
- Risks:
  - `invert` means “does inversion require inversion”, so semantics are hardware-quirk oriented rather than generic.
- Study notes:
  - This header is minimal because most of the complexity sits in the implementation and private register map.

## `sources/bpf-next/drivers/media/dvb-frontends/s5h1420_priv.h`
- Purpose: private register-name enum for S5H1420.
- Important symbols/config:
  - `enum s5h1420_register` assigns symbolic names to byte addresses across PLL, QPSK, loop, FEC/Viterbi, MPEG, DiSEqC, RF, and error registers.
- Dependencies/integration:
  - Used heavily by `s5h1420.c` for readability in tuning/setup paths.
- Risks:
  - Pure register alias file; correctness depends entirely on matching silicon definitions.
- Study notes:
  - Useful as a map when following `s5h1420_set_frontend()` and post-lock tuning.

## `sources/bpf-next/drivers/media/dvb-frontends/s5h1432.c`
- Purpose: incomplete Samsung S5H1432 DVB-T demodulator driver skeleton.
- Important symbols/config:
  - Provides raw 8-bit register read/write helpers and basic init / bandwidth / IF programming.
  - `s5h1432_set_frontend()` retunes only when frequency changes, programs bandwidth and IF, and does repeated soft resets.
  - `s5h1432_init()` writes a fixed init sequence and defaults to serial mode.
- Dependencies/integration:
  - Attach-style DVB frontend; expects a tuner via `fe->ops.tuner_ops.set_params`.
- Risks:
  - Most reporting ops are stubbed and always return 0: `read_status`, `read_signal_strength`, `read_snr`, `read_ucblocks`, `read_ber`, `get_tune_settings`.
  - `attach()` does not probe hardware presence.
  - Tuning flow duplicates bandwidth/IF programming and reset sequence, suggesting unfinished or cargo-cult logic.
- Study notes:
  - Treat this as a partial implementation rather than a production-complete demod driver.
  - The visible code only covers initialization and coarse retuning.

## `sources/bpf-next/drivers/media/dvb-frontends/s5h1432.h`
- Purpose: public config and attach API for S5H1432.
- Important symbols/config:
  - Defines top I2C address and several IF-frequency constants.
  - `struct s5h1432_config` mirrors other Samsung headers: output mode, GPIO, MPEG timing, QAM/VSB IFs, inversion, status mode.
- Dependencies/integration:
  - Consumed by callers of `s5h1432_attach()`.
- Risks:
  - `S5H1432_VSB_IF_DEFAULT` and `S5H1432_QAM_IF_DEFAULT` reference `s5h1432_IF_44000` with wrong case; if used, those macros will not expand to the defined symbol.
- Study notes:
  - The header looks template-derived from ATSC/QAM drivers even though implementation is DVB-T only.

## `sources/bpf-next/drivers/media/dvb-frontends/s921.c`
- Purpose: Sharp S921 ISDB-T/1seg frontend driver, combining demod and PLL tuning over I2C.
- Important symbols/config:
  - `s921_bandselect[]` maps RF frequency ranges to tuner band register values.
  - Large `s921_init[]`, `s921_prefreq[]`, `s921_postfreq[]` tables implement initialization and retune sequences.
  - `s921_pll_tune()` computes PLL offset from RF frequency and programs frequency-dependent registers.
  - `s921_read_status()` infers lock from demod status registers `0x81/0x82`.
  - `tune()` uses hardware-tune algorithm style (`DVBFE_ALGO_HW`).
- Dependencies/integration:
  - Attach-style frontend using raw I2C against a single demod address from `s921_config`.
- Risks:
  - Status decoding is acknowledged as poorly understood; lock logic is heuristic.
  - Signal strength is effectively binary lock/not-lock, not analog strength.
  - Many “FIXME” comments indicate incomplete knowledge of tuner bands and non-auto modes.
- Study notes:
  - This driver is table-heavy and reverse-engineered in tone.
  - Frequency programming is the main nontrivial logic.

## `sources/bpf-next/drivers/media/dvb-frontends/s921.h`
- Purpose: public config and attach API for S921.
- Important symbols/config:
  - `struct s921_config` contains only the demod I2C address.
  - Declares `s921_attach()` and `s921_get_tuner_i2c_adapter()`, though the implementation shown only defines `attach()`.
- Dependencies/integration:
  - Bridge code uses this as a very small instantiation contract.
- Risks:
  - Header/API surface suggests tuner-I2C support, but no implementation is visible here.
- Study notes:
  - This mismatch is worth checking elsewhere in the tree if deeper study continues.

## `sources/bpf-next/drivers/media/dvb-frontends/si2165.c`
- Purpose: Silicon Labs Si2161/Si2165 DVB-T and DVB-C demodulator driver with regmap-based register access and optional firmware upload.
- Important symbols/config:
  - `struct si2165_state` tracks chip identity, calculated clocks, frontend stats, and firmware state.
  - Register helpers support 8/16/24/32-bit accesses over a 16-bit regmap.
  - `si2165_init_pll()` derives PLL divisors and resulting `fvco_hz`, `adc_clk`, `sys_clk` from reference clock.
  - `si2165_upload_firmware()` parses a custom firmware block format, uploads through DCOM registers, and verifies CRC.
  - `si2165_set_frontend_dvbt()` / `_dvbc()` program mode-specific register lists plus oversampling and IF shift.
  - `si2165_read_status()` reports DVBv5 CNR and BER counters from demod registers.
- Dependencies/integration:
  - I2C driver using `regmap`, `request_firmware()`, DVB frontend API, and tuner `get_if_frequency` / `set_params`.
  - Probe returns a frontend pointer through `si2165_platform_data`.
- Risks:
  - IF programming hard-requires tuner `get_if_frequency`; without it `set_frontend()` fails.
  - Much of the mode setup is magic-register programming with sparse comments.
  - Firmware format parsing is strict; malformed size/alignment/header immediately aborts init.
- Study notes:
  - The driver is significantly more structured than older raw-I2C demods.
  - Clock derivation and firmware loading are the two main study areas.

## `sources/bpf-next/drivers/media/dvb-frontends/si2165.h`
- Purpose: public platform-data contract for Si2165.
- Important symbols/config:
  - `si2165_platform_data` provides output `fe`, chip power mode, reference clock, and spectrum inversion.
  - Mode constants distinguish external-clock vs crystal operation.
- Dependencies/integration:
  - Used by board/bridge code to instantiate the I2C driver and receive the frontend.
- Risks:
  - Header comment lists `240000000` as a possible `ref_freq_hz`; implementation accepts only up to `27000000`, so the comment appears inconsistent with code.
- Study notes:
  - Small header; real hardware contract lives in the probe/init code.

## `sources/bpf-next/drivers/media/dvb-frontends/si2165_priv.h`
- Purpose: private Si2165 definitions: firmware filename, internal config mirror, statistics constants, and register map.
- Important symbols/config:
  - `SI2165_FIRMWARE_REV_D` selects firmware for rev-D hardware.
  - `struct si2165_config` mirrors platform data after probe.
  - `STATISTICS_PERIOD_*` constants define BER sampling windows.
  - Large `REG_*` list is the symbolic register namespace for the implementation.
- Dependencies/integration:
  - Included only by `si2165.c`.
- Risks:
  - As with other private register headers, enum correctness is foundational.
- Study notes:
  - Useful as a glossary when following firmware upload and mode programming.

## `sources/bpf-next/drivers/media/dvb-frontends/si2168.c`
- Purpose: Silicon Labs Si2168 DVB-T/T2/C demodulator driver with firmware-command transport, firmware loading, TS bus control, and tuner I2C muxing.
- Important symbols/config:
  - `si2168_cmd_execute()` is the core command engine: optional write, poll for ready/error bits, then read response.
  - `si2168_ts_bus_ctrl()` programs TS mode and tri-state behavior.
  - `si2168_init()` handles cold vs warm boot, firmware download in old/new formats, version query, and stats initialization.
  - `si2168_set_frontend()` maps Linux delivery systems/bandwidths into firmware commands, configures symbol rate for DVB-C, optional T2 PLP selection, and re-enables TS.
  - `si2168_read_status()` issues system-specific status commands and converts firmware BER/UCB/CNR reporting into DVBv5 stats.
  - Probe identifies chip revision, chooses firmware file, and creates an `i2c_mux_core` for the tuner bus.
- Dependencies/integration:
  - Uses raw I2C command protocol rather than regmap.
  - Integrates with tuner drivers through the mux adapter returned in `si2168_config`.
  - Depends on firmware blobs named in `si2168_priv.h`.
- Risks:
  - Driver behavior depends heavily on firmware version; sleep explicitly invalidates “warm” state for newer firmware.
  - Command sequences are opaque, firmware-specific magic constants with little semantic labeling.
  - `set_frontend()` assumes tuner programming can happen before and after demod configuration without additional locking beyond command mutex.
- Study notes:
  - The command transport and firmware lifecycle are the key abstractions here.
  - This is a modern firmware-driven demod, unlike the register-heavy older Samsung/Sharp parts.

## `sources/bpf-next/drivers/media/dvb-frontends/si2168.h`
- Purpose: public config for Si2168 instantiation.
- Important symbols/config:
  - `struct si2168_config` returns both frontend and tuner-side I2C adapter.
  - Defines TS mode constants and flags for clock inversion, gapped clock, and spectral inversion.
- Dependencies/integration:
  - Consumed by bridge drivers before probing the I2C demod.
- Risks:
  - TS configuration is packed into bitflags/constants that are later combined directly into firmware property values.
- Study notes:
  - This header mostly describes board integration choices, not demod capabilities.

## `sources/bpf-next/drivers/media/dvb-frontends/si2168_priv.h`
- Purpose: private Si2168 state and firmware-command definitions.
- Important symbols/config:
  - Firmware filenames for A20/A30/B40/D60 silicon.
  - `struct si2168_dev` stores mutex, mux, frontend, detected chip/version, firmware file, TS mode flags, and active/warm/initialized state.
  - `struct si2168_cmd` is the fixed-size command buffer used by all firmware transactions.
- Dependencies/integration:
  - Included by `si2168.c`; depends on I2C mux, firmware, and DVB frontend headers.
- Risks:
  - `SI2168_ARGLEN` bounds every command; firmware format/parser must never exceed it.
- Study notes:
  - Read this first before tracing `si2168_cmd_execute()` and probe/init paths.
