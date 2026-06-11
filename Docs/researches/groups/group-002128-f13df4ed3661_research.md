## `sources/bpf-next/drivers/media/dvb-frontends/tua6100.h`
- Purpose: public attach header for the Infineon `tua6100` PLL tuner frontend.
- Important symbols: `tua6100_attach(struct dvb_frontend *fe, int addr, struct i2c_adapter *i2c)` wires the tuner onto an existing DVB frontend; the fallback inline stub returns `NULL` when `CONFIG_DVB_TUA6100` is unreachable.
- Dependencies: Linux I2C core and DVB frontend types via `<linux/i2c.h>` and `<media/dvb_frontend.h>`.
- Integration role: board drivers can compile against a stable attach API without open-coding Kconfig checks.
- Risks: callers must handle `NULL` both for probe failure and for Kconfig-disabled builds; stub only logs a warning.
- Study notes: this is a standard Linux DVB attach-header pattern.

## `sources/bpf-next/drivers/media/dvb-frontends/ves1820.c`
- Purpose: DVB-C demodulator driver for the VLSI `VES1820`, exposing a `dvb_frontend` and programming the chip over I2C.
- Important symbols: `struct ves1820_state` stores bus/config/runtime state; `ves1820_inittab[]` is the power-on register image; `ves1820_attach()` probes by reading register `0x1a`; `ves1820_ops` binds DVB callbacks.
- Core logic: `ves1820_set_symbolrate()` computes `BDR/BDRI/SFIL/NDEC` from `symbol_rate` and `config->xin`; `ves1820_set_parameters()` maps QAM modes to register tables and programs the tuner first via `tuner_ops.set_params`; `ves1820_get_frontend()` reconstructs inversion/modulation and AFC-adjusted frequency.
- Dependencies: Linux I2C transfer API, DVB frontend core, tuner callback contract, and `ves1820_config` from the companion header.
- Integration role: acts as the demod half of a DVB-C frontend stack; relies on an attached tuner for RF tuning and optionally closes an I2C gate after tuner access.
- Risks: register programming is table/magic-number heavy; most write paths ignore `ves1820_writereg()` failures after logging; `readreg()` returns the read buffer even on transfer failure; status decoding includes a `/* XXX FIXME! */` mapping `CARRIER` to `VITERBI`; frequency reconstruction depends on cached `p->frequency/symbol_rate`.
- Study notes: symbol-rate setup is the most hardware-specific part; probe identity check is minimal (`0x1a & 0xf0 == 0x70`).

## `sources/bpf-next/drivers/media/dvb-frontends/ves1820.h`
- Purpose: exported config/API header for `ves1820`.
- Important symbols: `VES1820_SELAGC_PWM`, `VES1820_SELAGC_SIGNAMPERR`; `struct ves1820_config` with `demod_address`, crystal `xin`, inversion quirk `invert`, and AGC source `selagc`; `ves1820_attach(...)`.
- Dependencies: DVB frontend/I2C types from `<linux/dvb/frontend.h>`.
- Integration role: board code supplies bus address and crystal frequency, then calls `ves1820_attach`.
- Risks: bitfield config fields are ABI-lightweight but can be compiler-layout sensitive if reused outside normal kernel C conventions.
- Study notes: `invert` and `selagc` are the key board-specific quirks referenced heavily in the `.c` file.

## `sources/bpf-next/drivers/media/dvb-frontends/ves1x93.c`
- Purpose: DVB-S demodulator driver for `VES1893` and `VES1993`.
- Important symbols: `struct ves1x93_state`; per-chip init tables `init_1893_tab/init_1993_tab` and write masks `*_wtab`; `ves1x93_attach()` identifies the chip via register `0x1e`; `ves1x93_ops` exposes DVB-S callbacks.
- Core logic: `ves1x93_set_symbolrate()` derives `BDR`, `BDRI`, filter ratio `FNR`, AGC config, and writes demod timing registers; `ves1x93_set_inversion()` intentionally swaps ON/OFF semantics due to hardware I/Q wiring; `ves1x93_set_frontend()` sequences tuner, inversion, FEC, and symbol rate.
- Status/metrics: `ves1x93_read_status()` retries inconsistent sync states up to 10 times; BER/SNR/signal/UC block functions read hardware counters and sometimes reset them.
- Dependencies: I2C transfer API, DVB frontend core, tuner callbacks, SEC voltage handling, and `ves1x93_config`.
- Integration role: sits between DVB core and an RF tuner; also provides `i2c_gate_ctrl` and LNB voltage control through demod registers.
- Risks: extensive magic register values; `ves1x93_readreg()` returns a negative transfer result truncated into `u8` on error; symbol-rate math is hardware-derived and branchy; `ves1993` requires a special-case avoidance of `ves1x93_clr_bit()` to prevent lock loss.
- Study notes: chip-detection side effects choose both init values and writable register masks, so behavior diverges materially between 1893 and 1993.

## `sources/bpf-next/drivers/media/dvb-frontends/ves1x93.h`
- Purpose: public attach/config header for the `ves1x93` demod family.
- Important symbols: `struct ves1x93_config` with `demod_address`, `xin`, and `invert_pwm`; `ves1x93_attach(...)`.
- Dependencies: DVB frontend header types.
- Integration role: board drivers provide the crystal frequency and PWM polarity quirk during attach.
- Risks: disabled-build inline stub returns `NULL`; callers must distinguish absence from probe failure only by logs/context.
- Study notes: only one board quirk is exposed here, and it feeds both init and runtime AGC programming in the implementation.

## `sources/bpf-next/drivers/media/dvb-frontends/z0194a.h`
- Purpose: header-only support helpers for the Sharp `z0194a` tuner, apparently used with an `stv0299` demodulator.
- Important symbols: `sharp_z0194a_set_symbol_rate()` chooses `aclk/bclk` from symbol-rate ranges and programs demod registers `0x13/0x14/0x1f/0x20/0x21`; `sharp_z0194a_inittab[]` is a register/value init script terminated by `0xff,0xff`.
- Dependencies: assumes `struct dvb_frontend` and an externally visible `stv0299_writereg()` helper; those are not declared here.
- Integration role: intended as data/helper inclusion rather than a standalone driver.
- Risks: hidden dependency on `stv0299_writereg()` makes this header tightly coupled and not self-contained; hard-coded rate buckets and init values are opaque.
- Study notes: useful as board/tuner glue data, not as an independently attachable component.

## `sources/bpf-next/drivers/media/dvb-frontends/zd1301_demod.c`
- Purpose: platform-driver-based DVB-T demodulator for ZyDAS `ZD1301`, plus an embedded I2C master bridge for downstream tuner access.
- Important symbols: `struct zd1301_demod_dev`; module parameter `gain`; register access wrappers `zd1301_demod_wreg/rreg` call platform-data callbacks; exported accessors `zd1301_demod_get_dvb_frontend()` and `zd1301_demod_get_i2c_adapter()`.
- Core logic: `zd1301_demod_init()` and `zd1301_demod_sleep()` write fixed register sequences; `zd1301_demod_set_frontend()` requires tuner callbacks `set_params` and `get_if_frequency`, validates IF exactly `36.15 MHz`, maps bandwidth to register `0x6a50`, then writes a long tune sequence; `read_status()` treats `0x6a24` in `(0x01..0x1f)` as lock.
- I2C bridge: `zd1301_demod_i2c_master_xfer()` translates a narrow subset of Linux I2C transactions into demod register operations, supporting write, read, and write-then-read with small payloads.
- Dependencies: platform bus, board-supplied `zd1301_demod_platform_data`, DVB frontend core, Linux I2C adapter registration, jiffies/usleep polling.
- Integration role: creates both a DVB frontend and a child I2C bus, so a board can stack a tuner behind the demod.
- Risks: hardware assumptions are strict and under-abstracted (`if_frequency` must equal one literal value); I2C bridge supports only limited message shapes and sizes; tuning uses magic register sequences with little semantic naming; `dev->gain` can be mutated at runtime from a module parameter with no locking.
- Study notes: this driver is more of a platform shim around opaque register scripts than a fully modeled demodulator.

## `sources/bpf-next/drivers/media/dvb-frontends/zd1301_demod.h`
- Purpose: public platform-data/API header for the `zd1301_demod` platform driver.
- Important symbols: `struct zd1301_demod_platform_data` with `reg_priv`, `reg_read`, and `reg_write`; exported getters for the owned `dvb_frontend` and `i2c_adapter`.
- Dependencies: platform device APIs, DVB frontend types, I2C adapter type.
- Integration role: parent device provides low-level register transport; consumers retrieve the frontend and bridge bus after probe.
- Risks: callback ABI is minimal and synchronous; no explicit locking or lifetime rules are encoded here.
- Study notes: the header shows the layering clearly: parent transport below, tuner on demod-owned I2C above.

## `sources/bpf-next/drivers/media/dvb-frontends/zl10036.c`
- Purpose: DVB-S silicon tuner driver for Zarlink `ZL10036`.
- Important symbols: `struct zl10036_state`; crystal/divider constants `_XTAL`, `_RDIV`, `_FR`; `zl10036_attach()` initializes the tuner and installs `zl10036_tuner_ops` into an existing frontend.
- Core logic: `zl10036_set_frequency()` converts requested kHz frequency into a PLL divider; `zl10036_set_bandwidth()` derives `br` and `bf` filter parameters from symbol-rate-derived bandwidth; `zl10036_set_gain_params()` programs RF gain path; `zl10036_set_params()` sequences gain, frequency, bandwidth, then polls the status lock bit.
- Dependencies: tuner is behind a demod I2C gate, so code conditionally uses `fe->ops.i2c_gate_ctrl`; depends on `zl10036_config`.
- Integration role: tuner-only attach driver augmenting an existing demod frontend’s `tuner_ops`.
- Risks: frequency math uses kHz-scaled values and fixed crystal assumptions; many register encodings come directly from the datasheet; attach/init open the I2C gate but error paths do not always explicitly close it before returning; lock polling is heuristic.
- Study notes: `state->br/state->bf` caching avoids unnecessary rewrites and triggers the RSD-off pulse only when filter width changes.

## `sources/bpf-next/drivers/media/dvb-frontends/zl10036.h`
- Purpose: public attach/config header for `zl10036`.
- Important symbols: `struct zl10036_config { u8 tuner_address; int rf_loop_enable; }`; `zl10036_attach(...)`.
- Dependencies: I2C and DVB frontend types.
- Integration role: demod/board code supplies tuner address and whether RF loop-through stays enabled.
- Risks: config surface is tiny; all other assumptions, notably crystal frequency, are fixed in the implementation.
- Study notes: `rf_loop_enable` is used both during init and gain programming.

## `sources/bpf-next/drivers/media/dvb-frontends/zl10039.c`
- Purpose: DVB-S tuner driver for Zarlink `ZL10039`.
- Important symbols: `struct zl10039_state`; `enum zl10039_reg_addr`; `zl10039_read/write/readreg/writereg`; `zl10039_attach()` probes `GENERAL` register low nibble for model ID.
- Core logic: `zl10039_init()` resets and wakes the tuner; `zl10039_set_params()` computes PLL divider `div`, filter cutoff `bf`, enables filter adjustment via `BASE1`, writes a 6-byte config block from `PLL0`, then disables adjustment.
- Dependencies: existing frontend with optional `i2c_gate_ctrl`, Linux I2C API.
- Integration role: tuner attach helper that populates `fe->ops.tuner_ops`.
- Risks: frequency/bandwidth formulas assume a fixed `10.111 MHz` crystal; no range validation beyond what callers provide; write buffer max is capped at 64 bytes but normal ops are tiny; error paths may leave the gate open inside `set_params`.
- Study notes: attach copies tuner name into `fe->ops.tuner_ops.info.name` before copying the full ops struct, which is a slightly unusual order but ends up overwritten by `zl10039_ops` only if that struct had its own `info.name` data.

## `sources/bpf-next/drivers/media/dvb-frontends/zl10039.h`
- Purpose: attach header for the `zl10039` tuner.
- Important symbols: `zl10039_attach(struct dvb_frontend *fe, u8 i2c_addr, struct i2c_adapter *i2c)`.
- Dependencies: relies on external inclusion of DVB/I2C types from surrounding code; this header itself includes none.
- Integration role: exposes the tuner attach API with a Kconfig-disabled stub.
- Risks: header is not self-sufficient for types; consumers must include the right frontend/I2C headers first.
- Study notes: very thin wrapper, no board config struct.

## `sources/bpf-next/drivers/media/dvb-frontends/zl10353.c`
- Purpose: DVB-T demodulator driver for Zarlink `ZL10353` and Intel `CE6230/CE6231` compatible IDs.
- Important symbols: `struct zl10353_state`; `zl10353_attach()` probes `CHIP_ID`; `zl10353_ops` exposes frontend callbacks; helper math in `zl10353_calc_nominal_rate()` and `zl10353_calc_input_freq()`.
- Core logic: `zl10353_set_parameters()` resets the demod, configures acquisition control from requested OFDM properties, selects bandwidth-specific clocks, writes nominal rate/input frequency, encodes TPS hints, then either calls an external tuner’s `set_params` or writes tuner PLL bytes via `calc_regs`, and finally triggers `FSM_GO` or `TUNER_GO`.
- Status/metrics: `zl10353_get_parameters()` decodes received TPS when lock is present; read-status/BER/SNR/strength/ucblocks map demod registers into DVB metrics; `ucblocks` accumulates over time in software.
- Dependencies: I2C transfer API, `zl10353_config`, private register enums from `zl10353_priv.h`, optional downstream tuner through I2C gate.
- Integration role: full DVB-T demod with optional internal secondary I2C bus handling for attached tuners.
- Risks: many magic register writes; tuner path splits between `no_tuner`, `tuner_ops.set_params`, and `tuner_ops.calc_regs`, so integration behavior depends strongly on board wiring; register read failures are surfaced inconsistently as negative ints or just logging; some bandwidth constants are described as extrapolated.
- Study notes: this file is the main behavioral center; `disable_i2c_gate_ctrl` exists because some boards hang if the internal bridge is enabled.

## `sources/bpf-next/drivers/media/dvb-frontends/zl10353.h`
- Purpose: config/API header for `zl10353`.
- Important symbols: `struct zl10353_config` with demod I2C address, ADC/IF frequencies, `no_tuner`, `parallel_ts`, `disable_i2c_gate_ctrl`, and optional clock register overrides `clock_ctl_1`/`pll_0`; `zl10353_attach(...)`.
- Dependencies: DVB frontend types.
- Integration role: board drivers describe electrical/clock topology and transport mode here.
- Risks: several integer fields use sentinel zero for default behavior, so zero is overloaded as “unspecified”.
- Study notes: config directly feeds reset-time register image and tune-time IF math.

## `sources/bpf-next/drivers/media/dvb-frontends/zl10353_priv.h`
- Purpose: private register/ID definitions shared by `zl10353.c`.
- Important symbols: chip IDs `ID_ZL10353`, `ID_CE6230`, `ID_CE6231`; `msb/lsb` macros; `enum zl10353_reg_addr` naming many demod registers.
- Dependencies: none besides normal C preprocessing.
- Integration role: gives symbolic names to otherwise opaque register numbers.
- Risks: register enum is partial, not a full datasheet model; raw helper macros assume integer-like arguments.
- Study notes: useful map when reading the demod programming flow in the implementation.

## `sources/bpf-next/drivers/media/firewire/Kconfig`
- Purpose: Kconfig entry point for FireWire DVB adapters.
- Important symbols/configuration: `config DVB_FIREDTV` tristate gated by `DVB_CORE && FIREWIRE`; nested `config DVB_FIREDTV_INPUT` defaults on when input and firedtv build modes are compatible.
- Dependencies: DVB core, FireWire subsystem, optionally input subsystem.
- Integration role: controls whether the `firedtv` composite driver and optional remote-control support are built.
- Risks: `DVB_FIREDTV_INPUT` is implicit/derived, so build behavior changes with `INPUT` tristate combinations.
- Study notes: only one adapter family is represented here.

## `sources/bpf-next/drivers/media/firewire/Makefile`
- Purpose: build rules for FireWire media drivers.
- Important symbols/configuration: `obj-$(CONFIG_DVB_FIREDTV) += firedtv.o`; composite object pulls in `firedtv-avc.o firedtv-ci.o firedtv-dvb.o firedtv-fe.o firedtv-fw.o`, with `firedtv-rc.o` added when `CONFIG_DVB_FIREDTV_INPUT` is enabled.
- Dependencies: directly mirrors the Kconfig options.
- Integration role: shows `firedtv` is a multi-file module with optional RC support.
- Risks: none in logic; main value is dependency visibility.
- Study notes: file grouping cleanly reflects AV/C control, CA, DVB core, frontend, FireWire backend, and RC handling split.

## `sources/bpf-next/drivers/media/firewire/firedtv-avc.c`
- Purpose: AV/C and CMP protocol engine for FireDTV/FloppyDTV over IEEE 1394, including tuning, PID filtering, CA messaging, remote control registration, and point-to-point connection management.
- Important symbols: `struct avc_command_frame/avc_response_frame`; many AVC/vendor opcode constants; `avc_write()` sends FCP commands and waits on `avc_wait`; `avc_recv()` demultiplexes responses and RC notifications; tuning helpers `avc_tuner_tuneqpsk`, `avc_tuner_dsd_dvb_c`, `avc_tuner_dsd_dvb_t`; CA helpers `avc_ca_*`; CMP helpers `cmp_establish_pp_connection()`/`cmp_break_pp_connection()`.
- Dependencies: `struct firedtv` from `firedtv.h`, low-level FireWire I/O wrappers `fdtv_read/write/lock`, DVB property enums, workqueues, mutexes, waitqueues, CRC32.
- Integration role: central control-plane module for the whole FireDTV stack; almost all high-level operations in other `firedtv-*` files route through here.
- Risks: heavy reliance on packed, hand-built protocol frames and magic byte layouts; many `FIXME` comments around response validation and resource allocation; some operations only partially validate lengths and contents; timing is based on sleeps/timeouts; CA object length parsing is simplistic.
- Study notes: read this file first for device semantics. The DVB-S path uses a vendor-specific QPSK command, while DVB-C/T use standard DSD/DSIT-style multiplex selection.

## `sources/bpf-next/drivers/media/firewire/firedtv-ci.c`
- Purpose: Conditional Access userspace interface for FireDTV, translating DVB CA ioctls into AV/C CA commands.
- Important symbols: `fdtv_ca_ioctl()` dispatches `CA_RESET`, `CA_GET_CAP`, `CA_GET_SLOT_INFO`, `CA_GET_MSG`, `CA_SEND_MSG`; helpers parse/send EN50221 tags like `APP_INFO_ENQUIRY`, `CA_INFO_ENQUIRY`, `CA_PMT`, `ENTER_MENU`; `fdtv_ca_register()` exposes the CA device.
- Dependencies: DVB CA core, `firedtv_tuner_status`, AV/C helpers from `firedtv-avc.c`.
- Integration role: optional CA device layered on top of the same FireWire tuner status/command channel.
- Risks: message handling is command-memory based (`ca_last_command`) and not obviously concurrency-safe; PMT parsing trusts on-wire lengths after only bounded checks; `poll` always reports readable; error mapping is coarse.
- Study notes: CA readiness is inferred from tuner-status bits, not from a separate CA state machine.

## `sources/bpf-next/drivers/media/firewire/firedtv-dvb.c`
- Purpose: DVB adapter/demux/net/frontend registration and PID feed management for FireDTV.
- Important symbols: `alloc_channel()/dealloc_channel()/collect_channels()` manage up to 16 hardware PID slots; `fdtv_start_feed()` and `fdtv_stop_feed()` map demux feeds onto hardware filters or full-TS mode; `fdtv_dvb_register()` builds the DVB adapter stack.
- Dependencies: DVB adapter, demux, dmxdev, dvb_net, frontend registration APIs, plus AV/C tuning/PID commands.
- Integration role: bridges Linux DVB demux abstractions onto the FireDTV hardware PID filter model.
- Risks: fixed 16-channel hardware limit; PID `8192` is treated specially as “get full TS”; demux stop logic follows standard DVB demux conventions but is intricate and easy to regress; synchronization is only around channel state, not broader device state.
- Study notes: channel slot index is stored in `dvbdmxfeed->priv`, so slot lifetime is tied to feed lifecycle.

## `sources/bpf-next/drivers/media/firewire/firedtv-fe.c`
- Purpose: frontend-facing DVB operations for FireDTV devices.
- Important symbols: `fdtv_dvb_init()` establishes FireWire CMP connection and starts ISO reception; `fdtv_sleep()` tears it down; `fdtv_set_frontend()` calls `avc_tuner_dsd`; `fdtv_frontend_init()` populates `dvb_frontend_ops/info` based on `fdtv->type`.
- Dependencies: AV/C/CMP helpers, ISO transport helpers, DVB frontend core.
- Integration role: presents a normal `dvb_frontend` to DVB core while internally speaking AV/C.
- Risks: `diseqc_send_burst()` is stubbed to always succeed without sending anything; read-status returns full lock whenever `no_rf` is clear, so status granularity is limited; frontend caps are hand-declared per model.
- Study notes: all real tuning/config work happens in `firedtv-avc.c`; this file is mostly API adaptation.

## `sources/bpf-next/drivers/media/firewire/firedtv-fw.c`
- Purpose: FireWire transport/backend for FireDTV: node transactions, isochronous MPEG-TS reception, FCP response handling, and device probe/remove.
- Important symbols: `node_req()` wraps `fw_run_transaction`; exported `fdtv_lock/read/write`; ISO constants and `struct fdtv_ir_context`; `handle_iso()` strips CIP/MPEG-TS headers and feeds packets into `dvb_dmx_swfilter_packets`; `handle_fcp()` routes incoming FCP responses to matching `firedtv`; `node_probe()` creates and registers a device instance.
- Dependencies: Linux FireWire core, DMA-backed ISO buffers, DVB demux software filter, `firedtv` protocol functions.
- Integration role: physical transport layer under the AV/C and DVB logic.
- Risks: FCP routing depends on generation/node_id matching and subunit heuristics; ISO receive path assumes fixed header sizes and packet packing; no explicit backpressure beyond requeueing; point-to-point resource allocation at IRM is still marked FIXME.
- Study notes: this file owns module init/exit and the IEEE1394 ID table, so it is the true module entry point.

## `sources/bpf-next/drivers/media/firewire/firedtv-rc.c`
- Purpose: remote-control input support for FireDTV.
- Important symbols: legacy `oldtable[]`, current `keytable[]`, `fdtv_register_rc()`, `fdtv_unregister_rc()`, `fdtv_handle_rc()`.
- Dependencies: input subsystem, workqueue cancellation during unregister, `firedtv` device container.
- Integration role: converts vendor RC scan codes delivered via AV/C notifications into Linux input key events.
- Risks: code-range decoding is table-driven and rigid; unsupported codes are dropped; no repeat handling beyond discrete press/release synthesis.
- Study notes: `keytable` is copied into a writable `input_dev->keycode`, enabling user remapping semantics through input APIs.

## `sources/bpf-next/drivers/media/firewire/firedtv.h`
- Purpose: shared internal declarations and device state for the FireDTV driver family.
- Important symbols: `struct firedtv_tuner_status` bitfield snapshot decoded from AVC tuner-status descriptor; `enum model_type`; `struct firedtv` aggregating device, DVB stack objects, CA/AVC state, RC state, transport state, and PID channel bookkeeping; cross-file function prototypes.
- Dependencies: extensive Linux DVB/media/input/workqueue/firewire-adjacent types.
- Integration role: central ABI between all `firedtv-*.c` compilation units.
- Risks: large mutable state object with limited encapsulation; bitfields in `firedtv_tuner_status` are layout-sensitive and only safe because producer/consumer are both local C code interpreting already-decoded bytes.
- Study notes: understanding `struct firedtv` is key to following ownership and locking across the subsystem.

## `sources/bpf-next/drivers/media/i2c/Kconfig`
- Purpose: major Kconfig menu for media I2C subdevices, covering camera sensors, lenses, flash, miscellaneous V4L2 subdevices, and legacy ancillary audio/video chips.
- Important symbols/configuration: `VIDEO_IR_I2C`; large `VIDEO_CAMERA_SENSOR` and `VIDEO_CAMERA_LENS` menus; many individual sensor/bridge/decoder/encoder configs with `depends on` and `select` relationships; downstream `source` inclusions for subdirectories.
- Dependencies: broad linkage to `VIDEO_DEV`, `I2C`, `MEDIA_CAMERA_SUPPORT`, GPIO/OF/ACPI/PM, and V4L2 helper libraries like `V4L2_CCI_I2C`, `MEDIA_CONTROLLER`, `V4L2_FWNODE`.
- Integration role: this is the build-time feature map for the whole media I2C subsystem.
- Risks: heavy use of `select` can pull in sizeable dependency sets implicitly; visibility of some legacy menus depends on `MEDIA_HIDE_ANCILLARY_SUBDRV`.
- Study notes: for the specific source files in this prompt, relevant symbols are `VIDEO_AD5820`, `VIDEO_ADP1653`, `VIDEO_ADV7170`, and `VIDEO_ADV7175`.

## `sources/bpf-next/drivers/media/i2c/Makefile`
- Purpose: compilation map for media I2C subdevice drivers.
- Important symbols/configuration: `obj-$(CONFIG_...) += ...` lines for every driver; composite objects/subdirectories for some families like `adv748x/`, `ccs/`, `cx25840/`, `et8ek8/`, `s5c73m3/`.
- Dependencies: mirrors Kconfig symbols.
- Integration role: converts config selections into concrete object lists.
- Risks: none in runtime behavior; useful mainly to verify module/object names and subdirectory structure.
- Study notes: confirms `ad5820.o`, `adp1653.o`, `adv7170.o`, and `adv7175.o` are standalone objects.

## `sources/bpf-next/drivers/media/i2c/ad5820.c`
- Purpose: V4L2 subdevice driver for the Analog Devices `AD5820/AD5821` voice-coil focus DAC.
- Important symbols: `struct ad5820_device`; `ad5820_update_hw()` packs focus position, ramp mode/time, and standby into a 16-bit status word; power helpers `ad5820_power_on/off`; single control `V4L2_CID_FOCUS_ABSOLUTE`.
- Dependencies: I2C, regulator framework, optional GPIO enable line, V4L2 subdev/control/entity APIs.
- Integration role: lens subdevice exposing focus movement control to a camera pipeline.
- Risks: only absolute focus is user-visible even though ramp parameters exist in state; power reference counting is manual; writes treat any non-negative `i2c_transfer` return as success, so partial-transfer handling is minimal.
- Study notes: the driver uses open/close and `.s_power` to manage regulator/GPIO state, and preserves lens settings across suspend/resume when powered.

## `sources/bpf-next/drivers/media/i2c/adp1653.c`
- Purpose: V4L2 flash LED driver for the Analog Devices `ADP1653`.
- Important symbols: `adp1653_update_hw()` programs LED mode, timeout, and intensities; `adp1653_get_fault()` latches/clears fault bits and forces LED mode off on faults; `adp1653_strobe()` performs software flash strobing; V4L2 flash controls are created in `adp1653_init_controls()`.
- Dependencies: I2C SMBus byte ops, DT/platform data via `struct adp1653_platform_data`, optional GPIO or board power callback, V4L2 subdev/control/entity APIs.
- Integration role: flash subdevice in a camera graph, with standardized V4L2 flash controls.
- Risks: TODOs note missing fault IRQ handling and hardware strobe; power policy is conservative and keeps the device powered while subdev users hold references; DT parsing requires specific child nodes/properties and fails hard otherwise.
- Study notes: fault handling is central: certain fault bits block strobe/torch/mode changes until cleared by rewriting outputs.

## `sources/bpf-next/drivers/media/i2c/adv7170.c`
- Purpose: V4L2 subdevice driver for Analog Devices `ADV7170/ADV7171` video encoders.
- Important symbols: `struct adv7170` caches 128 registers plus current norm/input; `adv7170_write_block()` uses raw I2C autoincrement when possible; init tables `init_NTSC` and `init_PAL`; routing and standard switching via `adv7170_s_routing()` and `adv7170_s_std_output()`.
- Dependencies: I2C SMBus/raw I2C, V4L2 subdev video/pad ops.
- Integration role: encoder subdevice that can either pass through decoder input or take playback input, and exposes media-bus format selection (`UYVY 2x8` or `1x16`).
- Risks: lots of magic register values; probe does not validate chip identity beyond bus responsiveness; width/height are not modeled in pad formats; inputs are integer-coded and partly board-specific.
- Study notes: register `0x07` bit `0x40` controls bus width, and reset is performed by toggling `TR0RST` after configuration changes.

## `sources/bpf-next/drivers/media/i2c/adv7175.c`
- Purpose: V4L2 subdevice driver for Analog Devices `ADV7175/ADV7176` video encoders.
- Important symbols: `struct adv7175`; shared/raw block-write helper; init tables `init_common`, `init_pal`, `init_ntsc`; `set_subcarrier_freq()` special-cases NTSC pass-through stability; `.s_power` writes register `0x01` to power up/down.
- Dependencies: I2C SMBus/raw I2C, V4L2 subdev core/video/pad ops.
- Integration role: encoder subdevice with three routing modes: decoder pass-through, playback, or color bar generator.
- Risks: SECAM support is explicitly described as an attempted PAL conversion and may be unstable; probe similarly lacks a real chip-ID check; format modeling is minimal; behavior depends on legacy board-specific routing assumptions.
- Study notes: compared with `adv7170`, this driver has a richer routing matrix and explicit power callback, but the overall design is similar: table-driven register programming plus simple pad-format toggling.
