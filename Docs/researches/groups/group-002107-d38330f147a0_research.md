## `sources/bpf-next/drivers/media/dvb-frontends/au8522_dig.c`
- Purpose: digital-side AU8522 demod driver for ATSC 8VSB and Annex B QAM64/256, exposing a `dvb_frontend` and programming the chip mostly through hard-coded register tables.
- Important symbols/config:
  - `debug`, `zv_mode` module params; `zv_mode` switches QAM256 init to a ZeeVee-compatible path.
  - `vsb_mse2snr_tab`, `qam64_mse2snr_tab`, `qam256_mse2snr_tab` map chip error metrics to SNR.
  - `au8522_set_if()`, `au8522_enable_modulation()`, `au8522_set_frontend()`, `au8522_read_status()` are the main control path.
  - `au8522_ops` advertises `SYS_ATSC` and `SYS_DVBC_ANNEX_B`.
- Dependencies: relies on `au8522.h`/`au8522_priv.h` for config/state plus shared helpers `au8522_writereg()`, `au8522_readreg()`, `au8522_init()`, `au8522_led_ctrl()`, `au8522_get_state()`.
- Integration role: sits between DVB core and tuner; drives tuner via `fe->ops.tuner_ops.set_params`, optionally opens/closes the demod I2C gate, then pushes demod register sequences and reports signal/BER/UCB metrics.
- Risks:
  - `au8522_attach()` does not stop after `au8522_get_state()` reports allocation failure case `0`; it proceeds to dereference `state`.
  - Lookup tables are threshold-based and depend on ordering; `vsb_mse2snr_tab` contains a duplicated `{43,142}` entry.
  - `zv_mode` changes timing and register space (`0x8xxx` style addresses), so behavior is board/source specific.
  - Signal strength is derived from SNR, not a hardware RSSI.
- Study notes: the file is mostly “firmware-less register scripting”; understanding mode switches means reading the static register tables and how `current_frequency/current_modulation` cache suppresses redundant retunes.

## `sources/bpf-next/drivers/media/dvb-frontends/au8522_priv.h`
- Purpose: shared private header for AU8522 analog/digital support.
- Important symbols/config:
  - `struct au8522_state` is the core shared object: I2C client/adapter, mode, frontend, analog V4L2 subdev state, LED and cached tuning state.
  - Mode constants `AU8522_ANALOG_MODE`, `AU8522_DIGITAL_MODE`, `AU8522_SUSPEND_MODE`.
  - Large register/magic-value namespace for analog TV decoder, digital demod, GPIO, audio, and preset operating values.
- Dependencies: pulls in both DVB and V4L2/media-controller headers plus `tuner-i2c.h`, showing this chip is a hybrid analog/digital device with shared state.
- Integration role: defines the ABI between `au8522_dig.c` and the common/analog implementation files via shared helpers and register constants.
- Risks:
  - Header is dense with raw register definitions and preset constants; maintainability depends on matching datasheet semantics not present here.
  - Many “still need to be refactored” style value defines suggest accumulated board-tuning knowledge rather than clean abstractions.
- Study notes: start with `struct au8522_state`, then the exported helper prototypes, then only the register blocks actually referenced by `au8522_dig.c` to avoid drowning in analog-only definitions.

## `sources/bpf-next/drivers/media/dvb-frontends/bcm3510.c`
- Purpose: Broadcom BCM3510 ATSC/QAM demod driver with embedded firmware download path and board-specific tuner programming.
- Important symbols/config:
  - `struct bcm3510_state` caches firmware/HAB status structures and a mutex protecting HAB command exchange.
  - Low-level I2C helpers `bcm3510_writebytes/readbytes`, HAB helpers `bcm3510_hab_send_request/get_response/do_hab_cmd`.
  - `bcm3510_set_frontend()` translates DVB modulation into firmware acquire commands and then calls the hard-coded tuner programming path.
  - `BCM3510_DEFAULT_FIRMWARE` and `bcm3510_download_firmware()` implement chunked RAM loading.
- Dependencies: requires `bcm3510.h` public config, `bcm3510_priv.h` register/command layouts, Linux firmware API, and a board callback `request_firmware`.
- Integration role: combines demod firmware bootstrap, demod status polling, and Panasonic CT10S tuner programming in one driver because the targeted Air2PC hardware hard-wires them together.
- Risks:
  - Very board-specific; tuner programming “is actually wrong” architecturally per the file comment, but embedded here anyway.
  - Several command-return values are ignored (`bcm3510_do_hab_cmd()` calls in refresh/tune/init paths), so stale state may be consumed.
  - `bcm3510_check_firmware_version()` is called but its result is ignored in `bcm3510_init()`.
  - Polling/timeouts are fixed sleeps; no interrupt-driven recovery.
- Study notes: the HAB command channel is the key abstraction. After that, the driver splits into three concerns: firmware boot, acquire/status commands, and custom tuner serial programming.

## `sources/bpf-next/drivers/media/dvb-frontends/bcm3510.h`
- Purpose: public attach/config header for BCM3510.
- Important symbols/config:
  - `struct bcm3510_config` exposes `demod_address` and a mandatory `request_firmware` callback.
  - `bcm3510_attach()` is gated by `CONFIG_DVB_BCM3510`; fallback stub logs and returns `NULL`.
- Dependencies: Linux DVB frontend and firmware headers.
- Integration role: minimal board-facing contract for instantiating the demod and delegating firmware retrieval to the parent driver.
- Risks: callback signature uses mutable `char *name`; old-style API surface and no explicit lifetime/ownership notes for firmware callback behavior.
- Study notes: this header is intentionally tiny; the real protocol and register surface lives in `bcm3510_priv.h`.

## `sources/bpf-next/drivers/media/dvb-frontends/bcm3510_priv.h`
- Purpose: private BCM3510 protocol description header.
- Important symbols/config:
  - `bcm3510_register_value` union maps many registers onto bitfields.
  - HAB command structs define acquire, tune, BERT, status, version, and AGC-control messages.
  - Firmware compatibility constants `BCM3510_DEF_*_VERSION`.
- Dependencies: none beyond basic types/macros; consumed heavily by `bcm3510.c`.
- Integration role: acts as the wire-format description for the firmware-driven acquisition processor and direct register access.
- Risks:
  - Bitfield layout is compiler/endianness sensitive in general; kernel code often relies on specific targets, but this remains subtle.
  - Packed structs and bitfields mirror hardware/firmware ABI exactly, so accidental edits are high-risk.
- Study notes: `CMD_*`/`MSGID_*` pairs are more important than the raw register union when tracing runtime behavior.

## `sources/bpf-next/drivers/media/dvb-frontends/bsbe1-d01a.h`
- Purpose: board preset header for an ALPS BSBE1-D01A frontend using the STV0288 demod.
- Important symbols/config:
  - `stv0288_bsbe1_d01a_inittab[]` is a register/value init script terminated by `0xff, 0xff`.
  - `stv0288_bsbe1_d01a_config` sets demod address `0x68`, `min_delay_ms = 100`, and points at the init table.
- Dependencies: `stb6000.h` and `stv0288.h`.
- Integration role: provides static board-specific configuration consumed by a larger card driver.
- Risks: pure magic-number table; correctness depends on undocumented hardware tuning external to this file.
- Study notes: there is no logic here; treat it as data defining one known-good demod startup profile.

## `sources/bpf-next/drivers/media/dvb-frontends/bsbe1.h`
- Purpose: ALPS BSBE1 DVB-S board support header for an STV0299-based frontend.
- Important symbols/config:
  - `alps_bsbe1_inittab[]` initializes the demod and DiSEqC/LNB-related settings.
  - `alps_bsbe1_set_symbol_rate()` chooses clocking registers based on symbol-rate bands and writes ratio bytes.
  - `alps_bsbe1_tuner_set_params()` programs tuner PLL bytes over I2C address `0x61`.
  - `alps_bsbe1_config` wires the STV0299 config, including `invert`, `mclk`, and symbol-rate callback.
- Dependencies: implicitly depends on STV0299 APIs (`stv0299_writereg`) and DVB frontend/tuner ops from the including compilation unit.
- Integration role: header-only board glue combining demod init data plus tuner programming.
- Risks:
  - `alps_bsbe1_tuner_set_params()` opens the I2C gate but never explicitly closes it on success.
  - Tuner math is fixed to a specific RF range and divider scheme; no abstraction for variant tuners.
- Study notes: useful as an example of old DVB header-includes-code style where small board drivers were encoded as static helpers.

## `sources/bpf-next/drivers/media/dvb-frontends/bsru6.h`
- Purpose: ALPS BSRU6 DVB-S board support header, similar style to `bsbe1.h`.
- Important symbols/config:
  - `alps_bsru6_inittab[]` is another STV0299 init script with threshold and lock-tuning values.
  - `alps_bsru6_set_symbol_rate()` mirrors the BSBE1 symbol-rate bucketing logic.
  - `alps_bsru6_tuner_set_params()` computes a rounded divider, selects a band byte, and writes to tuner I2C address `0x61`.
  - `alps_bsru6_config` additionally sets `lock_output` and `volt13_op0_op1`.
- Dependencies: same STV0299-style environment as other board headers.
- Integration role: static per-board configuration and tuner callback bundle for inclusion by higher-level card drivers.
- Risks:
  - Same gate-control asymmetry as `bsbe1.h`: gate is opened but not explicitly closed here.
  - Uses hard-coded frequency threshold `1530000` to switch tuner byte `buf[3]`.
- Study notes: compare with `bsbe1.h` to see how board variants share structure but differ in init tables and tuner control bytes.

## `sources/bpf-next/drivers/media/dvb-frontends/cx22700.c`
- Purpose: Conexant CX22700 DVB-T demod driver with direct register programming.
- Important symbols/config:
  - `struct cx22700_state` holds only I2C/config/frontend; there is little local caching.
  - `init_tab[]` is the chip startup script.
  - Core control path: `cx22700_set_inversion()`, `cx22700_set_tps()`, `cx22700_set_frontend()`, `cx22700_get_tps()`.
  - `cx22700_ops` exposes DVB-T-only capabilities and an I2C gate control callback.
- Dependencies: only `cx22700.h` plus DVB/I2C APIs.
- Integration role: translates DVB-T TPS parameters into register writes and proxies tuner access through a simple gate register.
- Risks:
  - `cx22700_set_tps()` appears to contain obvious register-address/value mixups in bandwidth handling:
    - `cx22700_readreg(state, 0x09 | 0x10)` reads register `0x19`, not register `0x09` ORed with bit `0x10`.
    - `cx22700_readreg(state, 0x09 & ~0x10)` still reads `0x09`.
  - Status considers `*status == 0x0f` as lock; this assumes exact bit composition rather than symbolic combination.
  - Signal and SNR are both just bitwise inversions of RS BER-derived values.
- Study notes: compact file, easy to trace end-to-end. The biggest thing to verify in real code review is the bandwidth register logic.

## `sources/bpf-next/drivers/media/dvb-frontends/cx22700.h`
- Purpose: public attach/config header for CX22700.
- Important symbols/config:
  - `struct cx22700_config` only contains `demod_address`.
  - `cx22700_attach()` is Kconfig-gated with a warning stub.
- Dependencies: Linux DVB frontend header.
- Integration role: minimal constructor surface for a simple demod with no firmware or board callbacks.
- Risks: none beyond the intentionally minimal API.
- Study notes: this header mirrors other classic frontend headers: one config struct, one attach symbol, one disabled stub.

## `sources/bpf-next/drivers/media/dvb-frontends/cx22702.c`
- Purpose: Conexant CX22702 DVB-T demod driver, newer/more featureful than CX22700 and supporting more autodetect paths.
- Important symbols/config:
  - `init_tab[]` startup register list.
  - `cx22702_set_tps()` handles tuner programming, inversion, bandwidth, auto/manual TPS selection, and acquisition restart.
  - `cx22702_get_tps()` decodes current TPS from hardware registers.
  - `config->output_mode` is applied in `cx22702_init()` via register `0xf8`.
- Dependencies: `cx22702.h`, DVB frontend/I2C APIs.
- Integration role: DVB-T demod backend that can operate in manual or auto TPS mode and can switch TS output format.
- Risks:
  - `p->code_rate_LP = FEC_AUTO; /* temp hack as manual not working */` means manual LP FEC requests are intentionally ignored.
  - `read_ucblocks()` computes an absolute difference between counters rather than handling wraparound as a monotonically increasing counter.
  - BER/SNR comments contain typos and the measurement mode branches differ slightly between BER and SNR paths; easy place for misinterpretation.
- Study notes: compared with CX22700, this driver exposes clearer auto/manual acquisition behavior and makes output-mode selection explicit.

## `sources/bpf-next/drivers/media/dvb-frontends/cx22702.h`
- Purpose: public attach/config header for CX22702.
- Important symbols/config:
  - `struct cx22702_config` has `demod_address` and `output_mode`.
  - Output mode constants: `CX22702_PARALLEL_OUTPUT`, `CX22702_SERIAL_OUTPUT`.
  - Standard Kconfig-gated `cx22702_attach()`.
- Dependencies: Linux DVB frontend header.
- Integration role: lets board drivers choose I2C address and TS output mode.
- Risks: narrow API surface means any further tuning must happen inside the driver, not via config.
- Study notes: the header’s main semantic contribution is TS output selection.

## `sources/bpf-next/drivers/media/dvb-frontends/cx24110.c`
- Purpose: Conexant CX24110 DVB-S demod driver with integrated 3-wire tuner programming and DiSEqC/LNB control.
- Important symbols/config:
  - `cx24110_regdata[]` is a detailed power-on/default register script.
  - Core tuning helpers: `cx24110_set_inversion()`, `cx24110_set_fec()`, `cx24110_set_symbolrate()`, `_cx24110_pll_write()`.
  - LNB/DiSEqC support via `cx24110_set_voltage()`, `cx24110_set_tone()`, `cx24110_send_diseqc_msg()`, `cx24110_diseqc_send_burst()`.
  - Cached stats fields `lastber`, `lastbler`, `lastesn0`.
- Dependencies: `cx24110.h`, DVB frontend APIs, jiffies/timing.
- Integration role: full DVB-S frontend implementation, including control-plane features often split between demod and external tuner/SEC chips.
- Risks:
  - Many comments explicitly note missing error handling and possible infinite waits in tuner auto-write loops.
  - `_cx24110_pll_write()` busy-waits on hardware state without timeout.
  - `cx24110_get_frontend()` adjusts `p->frequency` by AFC without storing original tuned frequency locally.
  - Metric scaling is ad hoc: signal strength uses AGC accumulator; SNR returns raw Es/N0 estimator.
- Study notes: this file is valuable for legacy DVB-S architecture: demod, tuner serial bus, and SEC live in one driver.

## `sources/bpf-next/drivers/media/dvb-frontends/cx24110.h`
- Purpose: public attach/config header for CX24110 plus a small PLL-write convenience wrapper.
- Important symbols/config:
  - `struct cx24110_config { u8 demod_address; }`
  - `cx24110_pll_write()` converts a 24-bit value into the 3-byte `fe->ops.write` format expected by the driver.
  - Kconfig-gated `cx24110_attach()`.
- Dependencies: Linux DVB frontend header.
- Integration role: small public surface for board drivers; the inline `pll_write` helper reflects the demod’s custom 3-wire tuner path.
- Risks: helper assumes the caller already knows the correct 24-bit packed PLL word layout.
- Study notes: unlike other headers, this one exposes a functional helper, not just attach/config.

## `sources/bpf-next/drivers/media/dvb-frontends/cx24113.c`
- Purpose: Conexant CX24113/CX24128 satellite tuner driver that plugs into an existing demod frontend as `tuner_ops`.
- Important symbols/config:
  - `struct cx24113_state` stores PLL/VCO/LNA/ICP tuning knobs plus current frequency and gain mode.
  - Low-level helpers `cx24113_set_parameters()`, `cx24113_calc_pll_nf()`, `cx24113_set_nfr()`, `cx24113_set_bandwidth()`, `cx24113_set_frequency()`.
  - `cx24113_agc_callback()` dynamically adjusts tuner gain using a lookup table and the demod’s `read_signal_strength`.
  - `cx24113_tuner_ops` provides init, set_params, get_frequency, get_status.
- Dependencies: `cx24113.h`, DVB tuner ops, I2C; assumes cooperating demod supplies `read_signal_strength`.
- Integration role: standalone tuner driver attached onto another frontend object rather than creating its own `dvb_frontend`.
- Risks:
  - Heavily magic-number driven PLL/gain logic with revision-specific branches (`0x43` vs `REV_CX24113`).
  - `cx24113_agc_callback()` casts a `u16 *` signal-strength callback argument to `s16 *`, relying on current cooperating implementation details.
  - Many settings are tuned through empirical thresholds, not externally configurable.
- Study notes: the interesting part is the PLL fractional-N calculation and how tuner AGC is cooperatively closed with the demod.

## `sources/bpf-next/drivers/media/dvb-frontends/cx24113.h`
- Purpose: public config/attach header for the CX24113/CX24128 tuner.
- Important symbols/config:
  - `struct cx24113_config` carries `i2c_addr` and crystal frequency `xtal_khz`.
  - Exposes `cx24113_attach()` and `cx24113_agc_callback()`.
- Dependencies: only forward declaration of `struct dvb_frontend` plus I2C type from includers.
- Integration role: board drivers use it to graft tuner ops onto an existing demod frontend.
- Risks: AGC callback is part of the public API and therefore couples users to this tuner’s gain-control model.
- Study notes: unlike demod headers, this one exports a callback hook intended to be invoked from outside the tuner driver.

## `sources/bpf-next/drivers/media/dvb-frontends/cx24116.c`
- Purpose: Conexant CX24116/CX24118 DVB-S/S2 demod+tuner driver with firmware upload, tuning commands, and DiSEqC/LNB support.
- Important symbols/config:
  - Many `CX24116_REG_*` and `CMD_*` definitions encode the firmware mailbox protocol.
  - `struct cx24116_tuning` caches requested/current delivery system, modulation, FEC, pilot, rolloff, inversion, frequency, and symbol rate.
  - `CX24116_MODFEC_MODES[]` maps DVB-S/DVB-S2 modulation+FEC combinations to firmware bytes.
  - `cx24116_firmware_ondemand()`, `cx24116_cmd_execute()`, `cx24116_load_firmware()` form the firmware transport layer.
  - `toneburst` and `esno_snr` module params alter DiSEqC burst behavior and SNR units.
- Dependencies: `cx24116.h`, Linux firmware API, board callbacks `set_ts_params` and `reset_device`.
- Integration role: full hardware-offload frontend; DVB core tuning requests are converted into firmware commands rather than direct register programming.
- Risks:
  - Firmware presence is mandatory but only loaded lazily on first command path.
  - `cmd_execute()` uses polling with a fixed retry count; firmware hangs degrade into timeout.
  - DVB-S2 “pilot auto” is emulated in software by retuning with flipped pilot, not by hardware autodetect.
  - Search/tune parameter bytes above `cmd.args[0x0e]` are magic values with only partial explanation.
- Study notes: this file is best understood as a mailbox protocol implementation. The `struct cx24116_tuning` cache is the bridge from DVB properties to command bytes.

## `sources/bpf-next/drivers/media/dvb-frontends/cx24116.h`
- Purpose: public config/attach header for CX24116/CX24118.
- Important symbols/config:
  - `struct cx24116_config` includes `demod_address`, `set_ts_params`, `reset_device`, `mpg_clk_pos_pol`, and `i2c_wr_max`.
  - Kconfig-gated `cx24116_attach()`.
- Dependencies: Linux DVB frontend header.
- Integration role: board-specific hooks are required for transport-stream wiring and reset sequencing, reflecting the firmware-centric bring-up path.
- Risks:
  - `u8 mpg_clk_pos_pol:0x02;` is an unusual bitfield width spelling; it works as width `2` but is stylistically odd and easy to misread.
  - `i2c_wr_max` materially affects firmware upload chunking; wrong values can break initialization.
- Study notes: this header shows exactly which parts of device initialization are delegated to the surrounding bridge/card driver.

## `sources/bpf-next/drivers/media/dvb-frontends/cx24117.c`
- Purpose: dual-demod DVB-S/S2 driver for CX24117/CX24132, derived from the CX24116 design but sharing one common private object across two frontends.
- Important symbols/config:
  - `struct cx24117_priv` is shared between both demods and holds I2C address, firmware state, and a mutex.
  - `struct cx24117_state` is per frontend and tracks `demod` index plus cached tuning and DiSEqC command state.
  - `cx24117_modfec_modes[]` mirrors CX24116 modulation/FEC mapping, with explicit AUTO entries for S2 modes.
  - `cx24117_get_priv()/release_priv()` use `hybrid_tuner_instance_list` and `tuner-i2c` helpers to share state.
  - Firmware loading is monolithic, then firmware commands are serialized with `priv->fe_lock`.
- Dependencies: `cx24117.h`, `tuner-i2c.h`, Linux firmware API, hybrid-tuner shared-state helpers.
- Integration role: exposes two logical frontends backed by one physical chip/firmware instance, coordinating shared firmware access and per-demod tuning/DiSEqC control.
- Risks:
  - Shared firmware and lock make concurrency correctness central; command execution outside the lock would be dangerous.
  - `read_ber()` appears wrong: it combines `buf[0]`/`buf[1]` twice instead of using all four BER bytes.
  - `get_frontend()` decodes modulation/FEC by indexing `cx24117_modfec_modes` via register-derived offsets; this is compact but brittle.
  - Soft auto-rolloff for DVB-S2 is implemented by repeated retunes, not hardware detection.
- Study notes: study the split between `cx24117_priv` and `cx24117_state` first; that is the main architectural difference from CX24116.

## `sources/bpf-next/drivers/media/dvb-frontends/cx24117.h`
- Purpose: public attach/config header for CX24117/CX24132.
- Important symbols/config:
  - `struct cx24117_config { u8 demod_address; }`
  - Kconfig-gated `cx24117_attach()` with a `dev_warn()` fallback.
- Dependencies: Linux DVB frontend header.
- Integration role: minimal external constructor API; dual-demod sharing is entirely hidden inside the implementation.
- Risks: public API does not expose demod index or board callbacks, so all multi-frontend coordination is implicit in internal shared-state logic.
- Study notes: intentionally sparse; the interesting behavior is all in the implementation’s shared-private-state machinery.
