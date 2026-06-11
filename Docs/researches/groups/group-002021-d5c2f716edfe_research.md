## `sources/bpf-next/drivers/input/misc/ad714x.c`
- Purpose: core AD714x CapTouch driver logic for buttons, sliders, wheels, and touchpads, shared across bus frontends via `ad714x_probe()`.
- Important symbols: `struct ad714x_chip` callbacks `read`/`write`; per-widget runtime structs in `struct ad714x_driver_data`; state machines keyed by `enum ad714x_device_state`; register definitions for stage config, ambient, CDC result, and interrupt status.
- Dependencies: Linux input core, platform data from `linux/input/ad714x.h`, bus-specific `read`/`write` implementations, PM ops exported as `ad714x_pm`.
- Integration role: detects chip ID, writes stage/system config from platform data, allocates one or more `input_dev`s, and services a threaded IRQ that dispatches to widget-specific state machines.
- Risks: touchpad code only fills `sensor_val[]` for `x_start_stage..x_end_stage`, but later Y-axis logic reads Y stages too; probe loops use `sd_plat->max_coord`, `wl_plat->max_coord`, and `tp_plat->x_max_coord/y_max_coord` without indexing by `i`, so multiple instances would inherit the first descriptor’s limits; touchpad debug string in `JITTER` path appears inverted relative to the condition.
- Study notes: the slider/wheel/touchpad position math is the main algorithmic content; common helpers `ad714x_cal_highest_stage()` and `ad714x_cal_abs_pos()` are reused heavily.

## `sources/bpf-next/drivers/input/misc/ad714x.h`
- Purpose: shared internal header for AD714x bus drivers.
- Important symbols: `STAGE_NUM`, `ad714x_read_t`, `ad714x_write_t`, and `struct ad714x_chip` carrying cached interrupt/data registers, platform/runtime pointers, mutex, product/version, and transfer buffer.
- Dependencies: Linux PM/types, opaque `struct ad714x_platform_data` supplied elsewhere, bus drivers that call `ad714x_probe()`.
- Integration role: defines the ABI between the common core and transport layers.
- Risks: `xfer_buf[16]` implies bus backends should stay within that transfer size contract.
- Study notes: almost all core state lives in `struct ad714x_chip`; transport drivers only need to populate bus ops and invoke probe.

## `sources/bpf-next/drivers/input/misc/adxl34x-i2c.c`
- Purpose: I2C transport wrapper for the ADXL345/346 core.
- Important symbols: SMBus byte/block helpers, raw-I2C fallback `adxl34x_i2c_read_block()`, `adxl34x_smbus_bops` and `adxl34x_i2c_bops`.
- Dependencies: I2C core, OF match table, shared core in `adxl34x.c`.
- Integration role: checks adapter capabilities, chooses block-read method, calls `adxl34x_probe()`, and wires PM/sysfs groups through the `i2c_driver`.
- Risks: raw fallback uses separate `i2c_master_send()` and `i2c_master_recv()` calls rather than a combined transaction.
- Study notes: runtime device-model differences are delegated to the common core; this file is almost entirely transport glue.

## `sources/bpf-next/drivers/input/misc/adxl34x-spi.c`
- Purpose: SPI transport wrapper for the ADXL345/346 core.
- Important symbols: SPI command macros, `adxl34x_spi_bops`, speed guards `MAX_SPI_FREQ_HZ` and `MAX_FREQ_NO_FIFODELAY`.
- Dependencies: SPI core and shared core in `adxl34x.c`.
- Integration role: enforces bus speed limits, decides whether FIFO pop delay compensation is needed, then calls `adxl34x_probe()`.
- Risks: FIFO timing behavior depends on `spi->max_speed_hz`; higher-speed setups rely on the common core’s delay path being correct.
- Study notes: `spi_write_then_read()` is used for multibyte sample fetches; single-register reads use `spi_w8r8()`.

## `sources/bpf-next/drivers/input/misc/adxl34x.c`
- Purpose: full ADXL345/346 accelerometer driver: register setup, IRQ handling, sysfs controls, input registration, PM, and calibration.
- Important symbols: large register/bitfield map, `struct adxl34x`, default platform config `adxl34x_default_init`, sysfs attributes `disable`, `calibrate`, `rate`, `autosleep`, `position`, and exported `adxl34x_probe()` / `adxl34x_pm`.
- Dependencies: bus ops from `adxl34x.h`, Linux input subsystem, platform data from `linux/input/adxl34x.h`.
- Integration role: central implementation used by both I2C and SPI frontends; handles tap/free-fall/activity/orientation events plus streaming XYZ data.
- Risks: `adxl34x_get_triple()` ignores the return value from `read_block()`, so failed reads still flow into cached/sample state; capability setup for orientation keys happens after `input_register_device()`, which is unusual and worth checking against input-core expectations.
- Study notes: event path is IRQ-driven and multiplexes many device features; power state is tied to input open/close plus suspend/resume and a writable `disable` sysfs knob.

## `sources/bpf-next/drivers/input/misc/adxl34x.h`
- Purpose: shared header for ADXL34x transport drivers.
- Important symbols: `struct adxl34x_bus_ops`, `adxl34x_probe()`, exported PM ops and sysfs group list.
- Dependencies: common core plus transport-specific bus drivers.
- Integration role: minimal contract between bus wrappers and core logic.
- Risks: none visible beyond the expected requirement that bus ops faithfully implement byte and block access.
- Study notes: all transport-specific behavior is collapsed into three callbacks and a `bustype`.

## `sources/bpf-next/drivers/input/misc/apanel.c`
- Purpose: Fujitsu Lifebook application/CD-panel button driver with optional mail LED support.
- Important symbols: BIOS-scanned `device_chip[]`, polling callback `apanel_poll()`, `mail_led_set()`, and boot-time `apanel_init()` ROM signature scan for `"FJKEYINF"`.
- Dependencies: SMBus I2C access, input polling, LED class, platform BIOS layout in ROM.
- Integration role: discovers panel capabilities from BIOS tables, binds an I2C client driver, polls latched button state, and exposes a blue mail LED if present.
- Risks: only one SMBus slave address is supported; global `device_chip[]` makes capability state process-wide rather than per-device; button latency is bounded by a 1000 ms default poll interval.
- Study notes: unusually, hardware discovery is done by raw ROM scanning before the I2C driver is added.

## `sources/bpf-next/drivers/input/misc/ariel-pwrbutton.c`
- Purpose: SPI power-button driver for the Dell Wyse 3020 “Ariel” embedded controller input path.
- Important symbols: packed `struct ec_input_response`, header decode macros `RESP_COUNTER/SIZE/TYPE`, `ec_input_read()`, and IRQ handler `ec_input_interrupt()`.
- Dependencies: SPI core and Linux input.
- Integration role: issues a fixed 5-byte SPI read request, tracks EC message counters, accepts keyboard-like response types, and maps scan codes `0x74`/`0xf4` to `KEY_POWER` press/release.
- Risks: only one key is supported; non-keyboard message types and unknown scan codes are discarded; no retry/recovery path beyond logging.
- Study notes: message counter filtering is the key correctness detail, preventing duplicate processing of stale EC responses.

## `sources/bpf-next/drivers/input/misc/arizona-haptics.c`
- Purpose: memless force-feedback haptics driver for Arizona MFD audio devices.
- Important symbols: `struct arizona_haptics`, async worker `arizona_haptics_work()`, `arizona_haptics_play()`, and `input_ff_create_memless()`.
- Dependencies: Arizona MFD core, regmap, ASoC DAPM.
- Integration role: scales rumble magnitude into a chip intensity byte, updates haptics registers, and enables/disables the `"HAPTICS"` DAPM pin.
- Risks: operation depends on `arizona->dapm` existing; no explicit state machine beyond a queued work item, so the last queued intensity wins.
- Study notes: `hap_act` changes the magnitude mapping and uses `effect->direction` to bias actuator drive.

## `sources/bpf-next/drivers/input/misc/atc260x-onkey.c`
- Purpose: power-button driver for ATC260x PMICs.
- Important symbols: per-SoC `struct atc260x_onkey_params`, `atc2603x_onkey_hw_init()`, IRQ handler `atc260x_onkey_irq()`, delayed-release poll via `atc260x_onkey_query()`, and parent property `reset-time-sec`.
- Dependencies: ATC260x MFD/regmap, platform IRQs, input core.
- Integration role: configures press/reset timing bits, reports `KEY_POWER`, disables IRQs until the input device is opened, and synthesizes release by polling because hardware only interrupts on assertion.
- Risks: release detection is delayed by 200 ms work rescheduling; only two PMIC variants are handled; long-press reset policy is driven from parent firmware properties.
- Study notes: the interesting part is the split between immediate press IRQ and deferred release emulation.

## `sources/bpf-next/drivers/input/misc/ati_remote2.c`
- Purpose: USB driver for ATI/Philips Remote Wonder II RF remotes, including mouse-like motion and per-mode keymaps.
- Important symbols: module params `channel_mask`/`mode_mask`, dual-URB design (`urb[0]` mouse, `urb[1]` key), `ati_remote2_input_mouse()`, `ati_remote2_input_key()`, dynamic keymap getters/setters, and USB PM/reset handlers.
- Dependencies: USB input, autosuspend, sysfs attribute groups.
- Integration role: claims two USB interfaces, filters by remote channel and mode, exposes EV_REL + EV_KEY input, and supports remapping by mode-scancode.
- Risks: state is moderately intricate across URBs, PM, and reset paths; device defaults are copied from module-global masks; mode key `0x3f` needs special filtering to avoid mouse-pad false key events.
- Study notes: the scancode space is effectively `(mode << 8) | hw_code`, which drives the custom keymap API.

## `sources/bpf-next/drivers/input/misc/atlas_btns.c`
- Purpose: ACPI opregion-backed button driver for Atlas wallmount touchscreens.
- Important symbols: address-space handler `acpi_atlas_button_handler()`, opregion setup callback, global `atlas_keymap[]`, and single global `input_dev`.
- Dependencies: ACPI platform device, input subsystem.
- Integration role: registers an ACPI address-space handler for region `0x81`; on ACPI writes, decodes key index from the low address bits and reports F1-F9 key events with `MSC_SCAN`.
- Risks: uses global `input_dev`/`atlas_keymap` rather than per-device storage; unexpected non-write accesses only log warnings.
- Study notes: the driver is event-driven by AML/firmware writes rather than polling or IRQs.

## `sources/bpf-next/drivers/input/misc/atmel_captouch.c`
- Purpose: I2C capacitive touch button driver for an Atmel/ATmega-based controller using a custom register protocol.
- Important symbols: `atmel_read()` with address+length echo checking, `REG_KEY_STATE`, ISR `atmel_captouch_isr()`, and per-button `keycodes[]`.
- Dependencies: I2C core, DT properties, Linux input.
- Integration role: reads initial button state, creates an input device from DT key definitions, and reports changed bits on threaded IRQ.
- Risks: code counts elements from `"linux,keymap"` but reads actual codes from `"linux,keycodes"`, which looks inconsistent; `of_property_count_u32_elems()` is stored in `u32 num_btn`, so a negative error would wrap before later capping.
- Study notes: the transport is not plain SMBus register I/O; the device echoes register and length and the driver validates the echoed register byte.

## `sources/bpf-next/drivers/input/misc/aw86927.c`
- Purpose: I2C haptics driver for AWINIC AW86927/AW86938 devices using on-chip SRAM waveform playback.
- Important symbols: large register map, model IDs `AW86927_CHIPID` / `AW86938_CHIPID`, synthetic sine `aw86927_waveform[]`, `aw86927_haptic_init()`, `aw86927_ram_init()`, memless FF callback `aw86927_haptics_play()`, and IRQ status logger.
- Dependencies: I2C regmap, reset GPIO, input force-feedback.
- Integration role: resets/detects the chip, configures boost and brake behavior, uploads a generated waveform into SRAM, and maps rumble magnitude to playback gain.
- Risks: no explicit locking around `level`, so rapid effect updates collapse to last queued work; detection supports AW86938, but OF matching only advertises `"awinic,aw86927"`; no explicit suspend/runtime PM path is present.
- Study notes: the main implementation interest is the SRAM header/data upload flow plus the model-specific PLAYCFG1 bit layout.

## `sources/bpf-next/drivers/input/misc/axp20x-pek.c`
- Purpose: power-button driver for AXP20x/AXP221 PMIC families, with startup/shutdown timing sysfs controls.
- Important symbols: `struct axp20x_time`, `struct axp20x_info`, sysfs attrs `startup`/`shutdown`, IRQ handler `axp20x_pek_irq()`, and Cherry Trail suppression logic in `axp20x_pek_should_register_input()`.
- Dependencies: AXP20x MFD/regmap IRQ domain, platform IRQ names `PEK_DBR`/`PEK_DBF`, ACPI/platform helpers.
- Integration role: exposes `KEY_POWER`, maps timing registers to human-readable milliseconds, and handles wakeup/suspend behavior for the PMIC button IRQs.
- Risks: timing stores choose the nearest supported register encoding rather than rejecting unsupported values; sysfs write path collapses regmap errors to `-EINVAL`; some platforms intentionally skip input registration to avoid duplicate power-button reporting.
- Study notes: the driver mixes PMIC configuration with input-event reporting, and the AXP288 path has extra suspend cleanup to suppress stale wakeup presses.

## `sources/bpf-next/drivers/input/misc/bma150.c`
- Purpose: I2C driver for Bosch BMA150/SMB380-compatible accelerometers with either IRQ-driven or polled reporting.
- Important symbols: register/bitfield definitions, `struct bma150_data`, default configuration `default_cfg`, helpers for mode/range/bandwidth/interrupt setup, `bma150_report_xyz()`, runtime-PM-aware open/close.
- Dependencies: platform data from `linux/bma150.h`, I2C SMBus block reads, input core, runtime PM.
- Integration role: validates chip ID, optionally uses platform-provided config/GPIO setup, initializes sensor registers, and publishes ABS_X/Y/Z samples.
- Risks: `bma150_initialize()` only checks the final control-register write in `cma3000_poweron`-style sequences? no, here writes are checked individually; more notable is that runtime PM and direct suspend/resume both manipulate mode, so state coupling matters; probe leaves device in sleep and depends on open/runtime PM to wake it.
- Study notes: raw axis extraction is packed 10-bit signed data spread over 6 bytes; `disable_irq_nosync()` is used around register writes when an IRQ is present.

## `sources/bpf-next/drivers/input/misc/cm109.c`
- Purpose: USB driver for CM109-based VoIP phones, exposing keypad events and buzzer control.
- Important symbols: protocol packet `struct cm109_ctl_packet`, multiple phone-specific keymap functions selected by module param `phone`, dual URBs (`urb_irq` and `urb_ctl`), matrix scan state `keybit/gpi`, and EV_SND buzzer handling.
- Dependencies: USB input, autosuspend, HID-like control/interrupt transfers.
- Integration role: selects one global phone layout at module init, scans the keypad matrix by writing GPO lines and reading GPI state, reports special mute/volume keys, and toggles a buzzer asynchronously or synchronously.
- Risks: keymap selection is module-global, so all attached devices share one phone layout; shutdown/reset/autosuspend paths are stateful and rely on spinlock/mutex coordination; transport recovery mostly logs and resubmits.
- Study notes: the keyboard matrix scan is the core mechanism; special keys live in `HID_IR0`, while matrix keys come from `HID_IR1`.

## `sources/bpf-next/drivers/input/misc/cma3000_d0x.c`
- Purpose: common core for the VTI CMA3000_D0x accelerometer.
- Important symbols: register map, `struct cma3000_accl_data`, bus-op macros `CMA3000_READ/SET`, mode/range conversion table `mode_to_mg`, exported lifecycle `cma3000_init()/exit()/suspend()/resume()`.
- Dependencies: platform data from `linux/input/cma3000.h`, bus-specific `struct cma3000_bus_ops`, threaded IRQ.
- Integration role: owns reset/power sequencing, IRQ sample decode, input device registration, and suspend/open state management used by bus frontends.
- Risks: `cma3000_poweron()` ignores return values from several threshold writes and only checks the final control write; threaded IRQ path does not validate individual axis register reads before decoding.
- Study notes: ABS_MISC is used as a binary free-fall indicator, while ABS_X/Y/Z carry scaled mg values derived from mode/range.

## `sources/bpf-next/drivers/input/misc/cma3000_d0x.h`
- Purpose: private core header for CMA3000 transport drivers.
- Important symbols: `struct cma3000_bus_ops` and exported core API prototypes.
- Dependencies: bus frontends and common core.
- Integration role: defines the narrow transport contract: `read`, `write`, `ctrl_mod`, and `bustype`.
- Risks: bus ops return plain ints with no richer error typing; callers rely on negative errno semantics.
- Study notes: suspend/resume are exported separately, so bus drivers provide their own PM wrappers around the common state machine.

## `sources/bpf-next/drivers/input/misc/cma3000_d0x_i2c.c`
- Purpose: I2C frontend for the CMA3000 common core.
- Important symbols: `cma3000_i2c_set()`, `cma3000_i2c_read()`, `cma3000_i2c_bops`, and thin probe/remove/PM wrappers.
- Dependencies: I2C SMBus byte access and the common core in `cma3000_d0x.c`.
- Integration role: translates device accesses into SMBus byte operations and delegates almost all logic to `cma3000_init()/exit()/suspend()/resume()`.
- Risks: none beyond the common core’s assumptions; transport only logs the string tag passed by callers.
- Study notes: `ctrl_mod` is fixed to I2C bus mode and injected into the CMA3000 control register by the common core.

## `sources/bpf-next/drivers/input/misc/cobalt_btns.c`
- Purpose: polled MMIO button driver for Cobalt hardware.
- Important symbols: debounce constants `BUTTONS_POLL_INTERVAL` and `BUTTONS_COUNT_THRESHOLD`, `cobalt_map[]`, `struct buttons_dev`, and polling handler `handle_buttons()`.
- Dependencies: platform MMIO resource, input polling.
- Integration role: maps a memory-mapped status register to key events with simple count-based debounce and `MSC_SCAN` reporting.
- Risks: uses `devm_ioremap()` directly rather than a resource-request helper; no IRQ path, so latency/power tradeoffs are fixed by the 30 ms poll interval.
- Study notes: press/release only fires once the count crosses or drops below the threshold, so chatter suppression is built into the polling loop.

## `sources/bpf-next/drivers/input/misc/cpcap-pwrbutton.c`
- Purpose: Motorola CPCAP power-button platform driver.
- Important symbols: `struct cpcap_power_button`, IRQ handler `powerbutton_irq()`, `cpcap_sense_virq()` usage, and DT compatible `"motorola,cpcap-pwrbutton"`.
- Dependencies: CPCAP MFD regmap helpers, platform IRQ, input core.
- Integration role: reports `KEY_POWER` based on the sensed virtual IRQ level and marks the device as wake-capable.
- Risks: very small wrapper; error handling is limited to logging failed IRQ-state reads.
- Study notes: actual pressed/released level comes from `cpcap_sense_virq()`, not from edge semantics alone.

## `sources/bpf-next/drivers/input/misc/cs40l50-vibra.c`
- Purpose: advanced haptics driver for CS40L50 using DSP-managed waveform banks, open wavetable uploads, and force-feedback custom effects.
- Important symbols: waveform bank ranges, `struct cs40l50_vibra_dsp`, `struct cs40l50_effect`, ordered workqueue-backed upload/play/erase workers, and FF hooks `upload`/`playback`/`erase`.
- Dependencies: CS40L50 MFD/regmap helpers, runtime PM, Linux FF input API.
- Integration role: exposes one `FF_PERIODIC + FF_CUSTOM` effect slot, interprets custom data as bank/index or OWT payload, optionally maps effects to DSP GPIO triggers, and serializes DSP memory operations through a dedicated workqueue.
- Risks: custom-data validation is thin: code reads `custom_data[0]` and sometimes `[1]` without first proving `custom_len` is large enough; OWT uploads depend on DSP free-space registers and list-maintained index bookkeeping.
- Study notes: RAM/ROM effects are referenced by index, while OWT effects are uploaded into DSP memory and reindexed on erase; playback loops sleep for the effect replay length inside workqueue context.
