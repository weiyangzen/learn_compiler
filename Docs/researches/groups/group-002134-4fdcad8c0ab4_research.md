## `sources/bpf-next/drivers/media/i2c/ds90ub953.c`
- Purpose: V4L2 subdevice driver for TI DS90UB953/UB971 CSI-2 serializers. It exposes the serializer as a media bridge, a GPIO provider, and a clock provider, and optionally adds a translated remote I2C adapter through `i2c-atr`.
- Important symbols: `struct ub953_data` is the central state holder; `ub953_read/write` and `ub953_read_ind/write_ind` implement direct and indirect register access with `reg_lock`; `ub953_gpiochip_probe`, `ub953_register_clkout`, and `ub953_subdev_init` layer GPIO/clock/media functionality on top of the hardware block.
- Configuration path: `ub953_parse_dt()` reads sink endpoint CSI-2 lane count and non-continuous clock flags; `ub953_hw_init()` reads strapped/overridden mode from `UB953_REG_MODE_SEL`, rejects unsupported modes, programs CSI lane config and I2C timings, and requires `clkin` for non-sync external-clock mode.
- Clocking details: clkout is synthesized from a derived FC rate with `rational_best_approximation()`. The code has separate formulas for UB953 and UB971 (`ub953_calc_clkout_ub953()` vs `ub953_calc_clkout_ub971()`), then exposes the result via common clock framework hooks.
- Media integration: routing is fixed 1:1 sink-to-source, format propagation is passthrough, and stream enable/disable simply forwards stream masks to the bound upstream source subdevice. `ub953_v4l2_notifier_register()` discovers and links the remote source endpoint.
- Dependencies: Linux `regmap`, `clk`, `gpio_chip`, V4L2 async/media APIs, device property/fwnode parsing, and platform data from `ds90ub9xx_platform_data` for ATR/back-channel context.
- Risks: only sync and non-sync-ext modes are supported; active stream state blocks format/routing updates; much behavior depends on platform data being pre-populated by a parent deserializer; indirect access target caching assumes all indirect accesses go through this driver’s lock.
- Study notes: probe order matters: regmap/clkin/DT parse -> HW init -> GPIO chip -> clkout -> V4L2 subdev -> optional remote ATR adapter. Removal tears down media/GPIO/ATR but clk provider is devm-managed.

## `sources/bpf-next/drivers/media/i2c/ds90ub953.h`
- Purpose: register and bitfield definitions shared by the serializer driver and by the deserializer when it programs remote serializers.
- Important symbols: direct register macros such as `UB953_REG_GENERAL_CFG`, `UB953_REG_MODE_SEL`, `UB953_REG_CLKOUT_CTRL*`, GPIO registers, error/status registers, and indirect-access registers `UB953_REG_IND_ACC_*`.
- Cross-file integration: `ds90ub953.c` uses these definitions for local device control; `ds90ub960.c` reuses serializer constants like `UB953_REG_RESET_CTL`, `UB953_REG_BC_CTRL`, indirect analog target IDs, and temperature-ramp-related fields while talking to serializers across the back channel.
- ABI/tooling relevance: this header is effectively the device register map contract for DS90UB953/UB971 support; changes here alter how both local and remote programming code interprets hardware state.
- Risks: it mixes UB953 and UB971-specific definitions in one header, so code must gate usage correctly; indirect register definitions are low-level and easy to misuse if target selection and address/data sequencing diverge from hardware expectations.
- Study notes: the header is narrowly scoped and data-only; the most important conceptual split is direct registers vs indirect blocks (`PAT_GEN`, `ANALOG`, `DIE_ID`).

## `sources/bpf-next/drivers/media/i2c/ds90ub960.c`
- Purpose: large multi-function V4L2/media bridge driver for TI DS90UB954/UB960/UB9702 deserializers. It manages RX/TX port configuration, FPD-Link III/IV link bring-up, stream routing, remote serializer discovery, and I2C address translation for downstream devices.
- Important symbols: `struct ub960_data` owns shared device state; `struct ub960_rxport` and `struct ub960_txport` model per-port configuration; `ub960_read/write/update_bits`, `ub960_rxport_*`, `ub960_txport_*`, and `ub960_*_ind*` provide paged shared/RX/TX/indirect register access under one manual `reg_lock`.
- Configuration path: `ub960_parse_dt()` builds RX/TX port objects from fwnode graph plus a custom `links` subtree. RX links parse `ti,cdr-mode`, `ti,rx-mode`, strobe/EQ overrides, serializer alias/address, and optional per-port VPOC regulators. TX ports parse CSI-2 endpoint lanes and exactly one link frequency.
- Hardware bring-up: `ub960_enable_core_hw()` powers regulators/refclk, toggles optional powerdown GPIO, resets the chip, validates revision/refclk status, and disables RX ports. RX initialization then splits into UB960/954 flow and UB9702-specific flow, with the latter containing extensive FPD4 AEQ/DFE/state-machine tuning and lock recovery workarounds.
- Remote-device integration: the driver creates an `i2c_atr` instance so downstream clients can be assigned per-port aliases (`ub960_atr_attach_addr/detach_addr`), then instantiates remote serializer I2C clients with `i2c_new_client_device()`. It also programs serializer back-channel settings and, for UB953, remote temperature-ramp registers over I2C passthrough.
- Media integration: the deserializer is a V4L2 subdev with RX sink pads and TX source pads. Routing is 1:1 per stream without sink-stream mixing. `ub960_configure_ports_for_streaming()` computes VC maps, programs RAW/CSI VC routing, and sets forwarding to TX0/TX1. Stream enable/disable cascades to bound source subdevices and enables/disables forwarding and CSI transmitters lazily.
- Event handling: IRQ handling is stubbed in interface only; actual runtime monitoring is polling via delayed work calling `ub960_handle_events()`. RX/TX status/error registers are decoded for diagnostics, and `log_status` prints deep port/link/AEQ statistics.
- Dependencies: `regmap` with driver-managed locking, `clk`, regulators, GPIO descriptors, `i2c-atr`, SMBus helpers, media/V4L2 async routing/frame-desc APIs, and serializer register definitions from `ds90ub953.h`.
- Risks: the file is state-heavy and hardware-quirk-heavy; many unsupported modes hard-fail; several flows rely on timing-sensitive sleeps/resets; polling is used instead of real IRQ support; serializer addition uses the parent adapter directly, which the file itself notes is architecturally imperfect for an FPD-Link topology.
- Study notes: best read order is register-access helpers -> DT parsing structs -> RX/TX init sequences -> V4L2 routing/streaming -> probe/remove. UB9702 support is materially different from UB954/UB960 and should be treated as a separate bring-up path inside the same driver.

## `sources/bpf-next/drivers/media/i2c/dw9714.c`
- Purpose: simple V4L2 lens/VCM driver for the Dongwoon DW9714 autofocus actuator.
- Important symbols: `struct dw9714_device` stores subdev, control handler, regulator, powerdown GPIO, and `current_val`; `dw9714_t_focus_vcm()` writes focus position; `dw9714_vcm_suspend()` and `dw9714_vcm_resume()` ramp lens position down/up in `DW9714_CTRL_STEPS` increments for smoother motion and lower current draw.
- Control model: exposes only `V4L2_CID_FOCUS_ABSOLUTE` with range `0..1023`; `dw9714_set_ctrl()` directly writes the DAC-formatted value using `DW9714_VAL()`.
- Power/runtime integration: `probe()` powers the device immediately, initializes subdev and controls, registers it asynchronously, then enables runtime PM. Subdev open/close map to `pm_runtime_resume_and_get()` and `pm_runtime_put()`.
- Dependencies: raw I2C writes via `i2c_master_send`, GPIO/regulator power sequencing, V4L2 control/subdev/event helpers, runtime PM.
- Risks: no register reads or device ID validation; suspend/resume silently continue after some I2C errors; probe powers hardware before runtime PM is enabled, so failures after power-up must unwind correctly.
- Study notes: this is a minimal “single-control lens driver” pattern compared with the more configurable DW9719/DW9768 drivers.

## `sources/bpf-next/drivers/media/i2c/dw9719.c`
- Purpose: CCI/regmap-based autofocus VCM driver covering several related Dongwoon parts: `DW9718S`, `DW9719`, `DW9761`, and `DW9800K`.
- Important symbols: `struct dw9719_device` stores model-specific mode bits plus user-configurable `sac_mode` and `vcm_freq`; `dw9719_power_up()` both detects the actual variant and programs model-specific operating registers; `dw9719_t_focus_abs()` writes the focus current register using CCI helpers.
- Configuration path: optional device properties `dongwoon,sac-mode`, `dongwoon,vcm-freq` (deprecated), and `dongwoon,vcm-prescale` override defaults chosen per detected model. Detection relies on `DW9719_INFO` for DW9719/DW9761, while DW9718S/DW9800K skip INFO probing.
- Power/runtime behavior: `probe()` powers up immediately to verify/configure the chip, then enables runtime PM with autosuspend. Suspend/resume gradually move the lens in `DW9719_CTRL_STEPS` increments before/after power transitions.
- Dependencies: `devm_cci_regmap_init_i2c()`, `cci_read/write`, regulator framework, runtime PM, V4L2 subdev/controls. This file uses the media CCI abstraction rather than raw SMBus calls.
- Risks: behavior differs substantially by model; incorrect compatible/match data would program wrong register layouts; property deprecation is only warned about, not blocked; focus writes are skipped when the device is runtime-suspended, so userspace must rely on cached control state.
- Study notes: the key distinction from `dw9714.c` is variant detection plus reusable CCI register access, making this driver more portable across related actuator chips.

## `sources/bpf-next/drivers/media/i2c/dw9768.c`
- Purpose: V4L2 lens driver for DW9768/GT9769-style actuators with AAC mode, prescaler, and calculated move timing.
- Important symbols: `struct dw9768` stores bulk regulators, focus control, AAC mode/timing/prescaler, and computed `move_delay_us`; `dw9768_cal_move_delay()` derives per-step wait time from AAC mode and clock division tables; `dw9768_init()` and `dw9768_release()` ramp the lens to target or zero in `DW9768_MOVE_STEPS`.
- Configuration path: optional fwnode properties `dongwoon,aac-mode`, `dongwoon,clock-presc`, and `dongwoon,aac-timing` override defaults before move-delay computation. Those values program `DW9768_AAC_PRESC_REG` and `DW9768_AAC_TIME_REG`.
- Power/runtime integration: runtime resume enables both regulators, waits `t_OPR`, and reinitializes the device plus current focus; runtime suspend ramps focus back to zero, sets power-down mode, then disables regulators. Probe optionally powers the device immediately depending on ACPI/OF + `CONFIG_PM` state.
- Dependencies: SMBus byte/word-swapped access, bulk regulators, V4L2 async/subdev/control APIs, runtime PM, ACPI/OF node helpers.
- Risks: initialization ignores the status register despite defining it; `dw9768_runtime_suspend()` ignores the return value of `dw9768_release()`; move timing is table-driven and assumes provided enum values are valid enough for hardware.
- Study notes: compared with the other VCM drivers, this one has the richest timing model and the clearest firmware-tunable motion parameters.

## `sources/bpf-next/drivers/media/i2c/dw9807-vcm.c`
- Purpose: autofocus VCM driver for DW9807, exposing one focus control and using explicit device-busy polling before DAC writes.
- Important symbols: `dw9807_i2c_check()` reads `DW9807_STATUS_ADDR`; `dw9807_set_dac()` uses `readx_poll_timeout()` to wait until the device is not busy before sending the 10-bit position split into MSB/LSB bytes; `dw9807_vcm_suspend/resume()` step the lens down/up and toggle the control register for power state.
- Control/runtime model: only `V4L2_CID_FOCUS_ABSOLUTE` is exposed; runtime PM and system sleep both reuse the same gradual motion helpers.
- Dependencies: raw I2C send/recv, `iopoll` timeout helpers, runtime PM, V4L2 subdev/control registration.
- Risks: no regulator/GPIO power integration, so actual power sequencing is assumed to be internal or externally managed; busy polling uses a small fixed retry budget; probe does not validate hardware identity.
- Study notes: the main differentiator here is bus-status polling before each DAC write, which is absent from the simpler DW9714 flow.

## `sources/bpf-next/drivers/media/i2c/et8ek8/Kconfig`
- Purpose: Kconfig entry enabling the Toshiba ET8EK8 camera sensor driver as `CONFIG_VIDEO_ET8EK8`.
- Important symbols/configuration: `tristate "ET8EK8 camera sensor support"` with a short help text describing the sensor and an example platform (Nokia N900).
- Integration role: controls whether the `et8ek8` objects in the sibling Makefile are built into the kernel or as a module.
- Risks: no explicit dependency clauses are shown here, so broader media/I2C prerequisites must come from surrounding Kconfig context not visible in this snippet.
- Study notes: minimal configuration file; all behavior is in the C sources.

## `sources/bpf-next/drivers/media/i2c/et8ek8/Makefile`
- Purpose: build recipe for the ET8EK8 driver.
- Important symbols/configuration: `et8ek8-objs += et8ek8_mode.o et8ek8_driver.o` splits the module across mode-table and driver logic objects; `obj-$(CONFIG_VIDEO_ET8EK8) += et8ek8.o` ties the composite object to the Kconfig option.
- Integration role: indicates that mode data is separated from runtime logic, which explains the external `meta_reglist`/register-list dependency used by `et8ek8_driver.c`.
- Risks: none in isolation, beyond the implicit dependency that `et8ek8_mode.o` must provide data structures expected by the driver.
- Study notes: useful hint that mode programming tables live outside the visible file subset.

## `sources/bpf-next/drivers/media/i2c/et8ek8/et8ek8_driver.c`
- Purpose: full V4L2 sensor driver for the Toshiba ET8EK8 5 MP camera sensor, including power sequencing, register-list-based mode programming, gain/exposure/test-pattern controls, frame format/interval negotiation, and OTP/private-memory dumping.
- Important symbols: `struct et8ek8_sensor` stores current format, power refs, controls, current mode reglist, and a cached 128-byte `priv_mem`; the driver relies heavily on external register-list data/types from `et8ek8_reg.h`, especially `meta_reglist`, `struct et8ek8_reglist`, and mode descriptors.
- Register programming model: raw I2C helpers support 8/16-bit accesses plus buffered multi-message writes. `et8ek8_i2c_write_regs()` interprets register sequences with terminators and delay markers, and `et8ek8_reglist_find_mode_fmt()` / `et8ek8_reglist_find_mode_ival()` select the closest supported mode from imported tables.
- Controls and streaming: `V4L2_CID_GAIN` maps through a static analog/digital gain table; `V4L2_CID_EXPOSURE` writes a 16-bit exposure register; `V4L2_CID_TEST_PATTERN` programs multiple test-pattern registers; `et8ek8_configure()` pushes the selected reglist then reapplies cached controls before `et8ek8_stream_on()`.
- Format/frame-interval API: the single source pad enumerates bus codes, sizes, and intervals from the imported reglists. Active-state format changes update `current_reglist` and recompute control ranges such as exposure max and pixel rate.
- Power and lifecycle: power is reference-counted with `power_count` under `power_lock`; `registered()` creates a sysfs `priv_mem` file, initializes hardware, imports/validates reglists, reads EEPROM/OTP into cache, and only then initializes controls. Open/close toggle power through the old-style subdev power API.
- Dependencies: clocks, reset GPIO, regulator, V4L2 subdev/media entity/control APIs, I2C core, and especially the unseen `et8ek8_reg.h`/`et8ek8_mode.o` data definitions.
- Risks: strong dependence on unseen register-list data correctness; uses legacy patterns like `.s_power`, `registered()`, and a sysfs binary-ish attribute for private memory; power sequencing comments explicitly note reset polarity is misinterpreted and should not be copied; OTP reads rely on magic register protocol and delays.
- Study notes: this file is best understood as “table-driven sensor core.” The algorithmic logic is mainly reglist selection, control translation, and power/reference management; actual sensor mode details live in the external mode tables not shown here.
