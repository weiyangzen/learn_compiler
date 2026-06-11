## `sources/bpf-next/drivers/input/touchscreen/ad7877.c`
- Purpose: SPI driver for Analog Devices AD7877, combining touchscreen sampling with auxiliary ADC, DAC, and limited GPIO exposure through sysfs.
- Important symbols/config:
  - Register map/macros define control words (`AD7877_REG_*`, `AD7877_*BIT`, `AD7877_MODE_*`).
  - `struct ad7877` holds persistent SPI message state, cached control words, input device, timer, and GPIO/DAC state.
  - `AD7877_MM_SEQUENCE` programs master-mode sampling of `Y+, X+, Z2, Z1`; `ad7877_setup_ts_def_msg()` builds the reusable IRQ-time SPI transaction.
  - Module param `gpio3` changes AUX3 behavior and sysfs visibility.
- Dependencies/integration:
  - Uses Linux SPI, input, PM, timers, sysfs attributes, and platform data from `linux/spi/ad7877.h`.
  - Probe configures device registers, validates the sequence register by readback, registers a threaded IRQ, and exports input events plus sysfs ADC/DAC/GPIO controls.
- Runtime behavior:
  - IRQ handler runs `spi_sync()` on the prebuilt multi-transfer message, then `ad7877_process_data()` computes pressure from `x/z1/z2` and reports `ABS_X`, `ABS_Y`, `ABS_PRESSURE`, `BTN_TOUCH`.
  - Pen-up is synthesized by a timer (`TS_PEN_UP_TIMEOUT`) rather than a dedicated release sample.
  - Single-ended auxiliary reads use `ad7877_read_adc()`, which temporarily changes power/reference settings around a one-shot conversion.
- Risks:
  - Most register writes in sysfs store paths ignore `ad7877_write()` errors, so user-visible state can diverge from hardware state.
  - Probe/setup writes (`SEQ1`, `CTRL1`, `CTRL2`, `EXTWRITE`) also mostly ignore write failures except for later readback.
  - Release detection depends on timer cadence, so missed IRQs or prolonged handler latency can stretch touch-up timing.
- Study notes: this driver is a direct “stateful SPI transaction” design, unlike the regmap-based AD7879 core; compare pressure math and power-state handling with `ads7846.c` and `ad7879.c`.

## `sources/bpf-next/drivers/input/touchscreen/ad7879-i2c.c`
- Purpose: I2C bus wrapper for AD7879-1/AD7889-1, delegating all device logic to the shared `ad7879_probe()` core.
- Important symbols/config:
  - `ad7879_i2c_regmap_config` uses 8-bit registers, 16-bit values, `max_register = 15`.
  - `AD7879_DEVID` is `0x79`, used by the core to validate chip identity.
- Dependencies/integration:
  - Requires SMBus word-data support and initializes a regmap via `devm_regmap_init_i2c()`.
  - Hooks into OF with compatible `"adi,ad7879-1"` and into the I2C ID table for `"ad7879"` / `"ad7889"`.
  - Exposes shared sysfs groups and PM ops from `ad7879.c`.
- Risks:
  - Very thin layer; failures are mostly transport capability or regmap init errors.
  - Device ID compatibility is intentionally broad in ID table, but actual acceptance is deferred to `ad7879_probe()`.
- Study notes: useful as the minimal example of splitting bus transport from shared touchscreen logic.

## `sources/bpf-next/drivers/input/touchscreen/ad7879-spi.c`
- Purpose: SPI bus wrapper for AD7879/AD7889, again delegating the touchscreen implementation to the shared core.
- Important symbols/config:
  - `MAX_SPI_FREQ_HZ` limits bus speed to 5 MHz.
  - SPI regmap uses 16-bit register/value widths and custom command flags: `AD7879_CMD_MAGIC`, `AD7879_CMD_READ`.
  - `AD7879_DEVID` is `0x7A`, matching the SPI variants.
- Dependencies/integration:
  - Creates transport with `devm_regmap_init_spi()`, then calls `ad7879_probe(&spi->dev, regmap, spi->irq, BUS_SPI, AD7879_DEVID)`.
  - OF compatible is `"adi,ad7879"`.
- Risks:
  - Probe hard-fails if `spi->max_speed_hz` exceeds the datasheet limit; there is no automatic clamping.
  - Like the I2C wrapper, all policy lives in the core; this file only establishes correct SPI framing.
- Study notes: compare with `ad7877.c` to see the shift from manual SPI message construction to regmap-backed access.

## `sources/bpf-next/drivers/input/touchscreen/ad7879.c`
- Purpose: Shared AD7879/AD7889 touchscreen core, bus-agnostic via regmap; also optionally exposes a single GPIO through gpiolib.
- Important symbols/config:
  - Register/control macros (`AD7879_REG_*`, `AD7879_MODE_*`, `AD7879_PM_*`) describe the whole device protocol.
  - `struct ad7879` stores regmap/device/input/timer state, cached control words, suspend/disable flags, and optional GPIO chip state.
  - `ad7879_parse_dt()` reads required `adi,resistance-plate-x` and optional timing/filter properties plus `touchscreen-swapped-x-y`.
  - Exported interfaces: `ad7879_probe()`, `ad7879_pm_ops`, `ad7879_groups`.
- Dependencies/integration:
  - Consumed by both SPI and I2C frontends; uses input core, regmap, PM, device properties, and optionally gpiolib.
  - Probe resets the chip, validates `REVID` against caller-supplied `devid`, programs cached `CTRL1/2/3`, requests IRQ, disables device initially, then registers input and GPIO.
- Runtime behavior:
  - IRQ bulk-reads four conversion registers (`XPLUS..Z2`), `ad7879_report()` computes resistance, delays reporting by one sample, and uses a pen-up timer to emit release.
  - Open/close drive actual hardware enable/disable; suspend/resume layer on top of that with `input->mutex` protection.
  - Sysfs `disable` toggles operation via `ad7879_toggle()`.
- Risks:
  - `ad7879_toggle()` logic appears inverted: when `disable == true` and `ts->disabled` is already true it calls `__ad7879_enable()`, and when `disable == false` with `!ts->disabled` it calls `__ad7879_disable()`. The final `ts->disabled = disable` assignment suggests a behavioral bug.
  - GPIO helper paths directly overwrite and write `cmd_crtl2`; correctness depends on serializing with `ts->mutex` only, not `input->mutex`.
  - Many internal `ad7879_write()` failures during enable/disable are logged but their callers often do not branch on them.
- Study notes: the one-sample delayed reporting is the main algorithmic distinction versus `ad7877.c`; it avoids emitting a possibly incomplete final sample.

## `sources/bpf-next/drivers/input/touchscreen/ad7879.h`
- Purpose: shared header exposing the AD7879 core interface to bus-specific drivers.
- Important symbols/config:
  - Declares exported sysfs groups (`ad7879_groups`), PM ops (`ad7879_pm_ops`), and the shared probe entry point `ad7879_probe(...)`.
  - Keeps the transport boundary narrow: callers provide `struct device *`, `struct regmap *`, IRQ, bus type, and expected device ID.
- Dependencies/integration:
  - Included by both `ad7879-i2c.c` and `ad7879-spi.c`.
- Risks:
  - No local structure definitions, so transport drivers cannot inspect core internals; all coordination happens through the probe contract.
- Study notes: clean example of a tiny bus/core split header in kernel input drivers.

## `sources/bpf-next/drivers/input/touchscreen/ads7846.c`
- Purpose: full-featured SPI touchscreen driver for ADS7843/7845/7846/TSC2046/AD7873-class controllers, including sensor/hwmon support, debouncing, pressure computation, power control, and DT/property parsing.
- Important symbols/config:
  - Protocol macros build command bytes (`READ_X/Y/Z1/Z2`, `PWRDOWN`, `READ_12BIT_SER`).
  - `struct ads7846` holds input device, regulator, pendown GPIO/hooks, debounce/filter state, reusable SPI messages, and suspend/disable state.
  - `struct ads7846_packet` describes batched SPI sample layout for X/Y/Z1/Z2 plus settle-skip counts.
  - Optional hwmon sysfs is compiled under `CONFIG_HWMON`.
- Dependencies/integration:
  - Uses SPI, regulators, GPIO descriptors, touchscreen property framework, hwmon, PM, and DT/platform-data parsing from `linux/spi/ads7846.h`.
  - Probe parses properties, configures pendown detection, allocates packet buffers, enables regulator, requests threaded IRQ, registers optional hwmon, primes the chip, and registers the input device.
- Runtime behavior:
  - Hard IRQ only checks pendown and wakes the thread; threaded IRQ polls while pen stays down.
  - `ads7846_read_state()` performs synchronized SPI sampling, optional HSYNC alignment, and filtering; `ads7846_report_state()` computes pressure and reports transformed coordinates through `touchscreen_report_pos()`.
  - Separate one-shot serial-read helpers back sensor sysfs attributes.
- Risks:
  - Complex control flow mixes IRQ-driven polling, wakeup handling, regulator state, optional custom callbacks, and mutable filter state; this is a high-maintenance driver.
  - Several code paths rely on the correctness of platform-supplied pendown state and debounce parameters; bad configuration can produce stuck touches or dropped samples.
  - `ads7846_setup_spi_msg()` mutates loop variable semantics (`cmd_idx == packet->cmds - 1` remapped to `ADS7846_PWDOWN`), which is correct but easy to misread during maintenance.
- Study notes: this file is the richest reference in the set for “classic resistive touchscreen over SPI” patterns: batched sampling, pressure estimation, debouncing, and shared input/hwmon exposure.

## `sources/bpf-next/drivers/input/touchscreen/apple_z2.c`
- Purpose: SPI driver for Apple Z2 touchscreens/Touch Bar devices, including mandatory firmware upload and runtime multitouch packet parsing.
- Important symbols/config:
  - Firmware format markers: `APPLE_Z2_FW_MAGIC`, load commands `LOAD_COMMAND_*`, HBPP blob header types.
  - `struct apple_z2` tracks SPI buffers, reset GPIO, input device, firmware name, boot completion, and packet counter parity.
  - `apple_z2_parse_touches()` interprets firmware-defined finger records into MT slots and width/orientation/touch-major fields.
- Dependencies/integration:
  - Uses SPI, firmware loading, GPIO reset, input MT, touchscreen property parsing, IRQs, and PM suspend/resume.
  - Probe allocates TX/RX buffers, requests IRQ initially disabled, reads `firmware-name`, sets up MT-capable input device, waits for reset completion, then boots the controller.
- Runtime behavior:
  - Boot path asserts reset, waits for an IRQ, uploads firmware blob-by-blob, optionally inserts a calibration blob from `apple,z2-cal-blob`, then starts normal packet reads.
  - IRQs mean different things depending on `booted`: boot completion before upload, packet availability afterward.
- Risks:
  - `apple_z2_read_packet()` trusts packet length derived from device data and reads that many bytes into a fixed 4000-byte `rx_buf`; there is no visible bounds check against buffer size.
  - Firmware parser treats malformed files as recoverable only through reset/reboot assumptions; there is no strong validation before partial upload.
  - `spi_get_device_id(spi)->driver_data` is used for the input name, so matching depends on a populated SPI ID table path.
- Study notes: this is firmware-loader-first hardware support, very different from the simpler register-driven controllers elsewhere in the manifest.

## `sources/bpf-next/drivers/input/touchscreen/ar1021_i2c.c`
- Purpose: compact I2C touchscreen driver for Microchip AR1020/AR1021 using fixed 5-byte touch packets.
- Important symbols/config:
  - Packet format constants: `AR1021_TOUCH_PKG_SIZE`, coordinate max values, command prefix `AR1021_CMD`, enable-touch command `AR1021_CMD_ENABLE_TOUCH`.
  - `struct ar1021_i2c` just carries client, input device, and a small receive buffer.
- Dependencies/integration:
  - Uses raw I2C transfer helpers, input core, OF matching, IRQ open/close gating, and simple PM.
  - Probe allocates input device, sets up single-touch `ABS_X/ABS_Y` + `BTN_TOUCH`, requests IRQ with `IRQF_NO_AUTOEN`, and registers the device.
- Runtime behavior:
  - `open()` sends the enable-touch command and enables IRQ.
  - IRQ handler reads one packet, validates the sync bit, decodes 12-bit X/Y, reports coordinates and touch state.
- Risks:
  - Resume unconditionally enables IRQ even though normal operation expects IRQ enable to follow `input->open()`, so suspended-but-closed devices can become active.
  - No checksum/length recovery beyond checking the sync bit; malformed packets are simply ignored.
- Study notes: good example of a minimal open/close-driven input device with almost no internal state.

## `sources/bpf-next/drivers/input/touchscreen/atmel_mxt_ts.c`
- Purpose: large I2C driver for Atmel maXTouch controllers covering object-table discovery, message processing, config updates, bootloader firmware flashing, multitouch/touchpad modes, optional V4L2 debug capture, and extensive PM/runtime handling.
- Important symbols/config:
  - Object protocol is central: `struct mxt_info`, `struct mxt_object`, many `MXT_*_Tn` object IDs, cached addresses/report-ID ranges in `struct mxt_data`.
  - Message dispatchers (`mxt_proc_t6_messages`, `mxt_proc_t9_message`, `mxt_proc_t100_message`, etc.) decode report IDs into input events.
  - Config/firmware paths: `mxt_update_cfg()`, `mxt_flash_fw()`, `mxt_load_fw()`, sysfs `update_fw`.
  - Optional T37 debug support exposes matrix diagnostic data as a V4L2 capture device.
- Dependencies/integration:
  - Uses I2C, regulators, GPIOs, touchscreen/input MT, firmware loader, ACPI/OF/property APIs, IRQs/completions, DMI quirks, and optional media/v4l2/vb2.
  - Probe powers the chip, optionally manages reset/wake GPIOs, requests IRQ disabled, initializes controller state via info-block/object-table parsing, then asynchronously requests config firmware.
- Runtime behavior:
  - Normal interrupt flow reads T5/T44 message streams and dispatches by report ID.
  - Startup may recover from bootloader mode; firmware flashing uses a distinct bootloader I2C address/state machine.
  - Input device type is chosen dynamically: touchpad if button arrays exist, touchscreen otherwise.
- Risks:
  - Very high complexity and broad responsibility make regressions likely: bootloader recovery, async config load, input reinitialization, PM, and optional V4L2 all share state.
  - Several flows intentionally continue after partial failures (config CRC mismatches, failed config update warnings, bootloader recovery fallback), so runtime state may be degraded but operational.
  - `request_firmware_nowait()` means object configuration can finish after probe returns; consumers must tolerate delayed input registration.
- Study notes: this is the most architecturally significant file in the set. Key study path is: info block parsing -> object table caching -> IRQ message dispatch -> optional config/firmware maintenance.

## `sources/bpf-next/drivers/input/touchscreen/auo-pixcir-ts.c`
- Purpose: I2C driver for AUO/PIXCIR in-cell touchscreens supporting up to two contacts plus optional wake-from-suspend behavior.
- Important symbols/config:
  - Register definitions cover coordinate bytes, touch area, interrupt config, and power mode.
  - `struct auo_pixcir_ts` stores I2C/input/GPIO handles, coordinate maxima, and a `touch_ind_mode` flag controlling IRQ-thread looping.
  - `auo_pixcir_int_config()` selects among controller interrupt modes; probe defaults to `AUO_PIXCIR_INT_TOUCH_IND`.
- Dependencies/integration:
  - Uses I2C SMBus block reads/writes, GPIO descriptors, input MT, waitqueues, OF/property parsing, and PM wake handling.
  - Probe requires `x-size`/`y-size`, obtains INT and reset GPIOs, reads firmware version, configures interrupt mode, requests IRQ, stops the device into deep sleep, then registers input.
- Runtime behavior:
  - IRQ thread can either process one sample or loop until pen-up in touch-indicate mode, polling the interrupt GPIO between reads.
  - Reports multitouch via `input_mt_sync()` and also mirrors the first finger to legacy single-touch ABS axes.
- Risks:
  - Uses older type-B-incompatible MT reporting style (`input_mt_sync`) instead of slots; intentional, but worth noting when comparing drivers.
  - `auo_pixcir_collect_data()` treats any out-of-range coordinate as zero, which can silently drop a contact rather than flag a transport error.
  - Suspend/resume behavior depends heavily on whether the device is marked wake-capable.
- Study notes: notable for combining dual-touch legacy reporting with controller-side interrupt-mode control and explicit sleep/deep-sleep transitions.

## `sources/bpf-next/drivers/input/touchscreen/bcm_iproc_tsc.c`
- Purpose: platform driver for Broadcom iProc on-chip touchscreen controller using memory-mapped registers exposed through a syscon regmap.
- Important symbols/config:
  - Register offsets and bitfields define FIFO/pen interrupts, control timing fields, and analog/power enable bits.
  - `struct tsc_param` captures both timing knobs (`scanning_period`, `debounce_timeout`, etc.) and touchscreen coordinate properties.
  - `iproc_default_config` mirrors hardware reset defaults except FIFO threshold.
- Dependencies/integration:
  - Uses platform bus, syscon/regmap, clocks, OF property parsing, and Linux input.
  - Probe looks up the shared syscon phandle `ts_syscon`, gets `tsc_clk`, parses DT properties, requests a shared IRQ, and registers a simple single-touch input device.
- Runtime behavior:
  - `iproc_ts_start()` enables the clock, programs thresholds/timing/power bits, and unmasks FIFO/pen interrupts.
  - IRQ handler clears W1C interrupt status, reports pen up/down, drains `fifo_threshold` coordinate entries, converts packed 16-bit words to 12-bit X/Y, and applies optional inversion.
- Risks:
  - The driver assumes the FIFO interrupt should yield exactly `fifo_threshold` valid samples; it does not inspect FIFO level, so stale/invalid reads rely on the `INVALID_COORD` sentinel.
  - No suspend/resume ops are present; lifecycle is open/close only.
  - DT property names here are generic/custom (`scanning_period`, `debounce_timeout`, etc.), not common touchscreen bindings.
- Study notes: unlike most files here, this is a platform/syscon driver rather than an external SPI/I2C controller.

## `sources/bpf-next/drivers/input/touchscreen/bu21013_ts.c`
- Purpose: Rohm BU21013 I2C multitouch driver for up to two fingers, with regulator and GPIO-managed chip enable.
- Important symbols/config:
  - Large register/bit constant set describes chip initialization sequence (`*_REG`, `BU21013_POS_MODE*`, thresholds, gains, etc.).
  - `struct bu21013_ts` keeps client/input/property state, power/reset/interrupt GPIOs, and stop flags.
  - `bu21013_init_chip()` programs the complete device operating mode register-by-register.
- Dependencies/integration:
  - Uses SMBus byte/block operations, input MT slots, touchscreen property parsing, regulator, GPIO descriptors, and PM.
  - Probe parses optional legacy flip/max properties, sets up MT slots with `INPUT_MT_TRACK | INPUT_MT_DROP_UNUSED`, powers the regulator, obtains “reset” GPIO used as chip-select, optionally gets interrupt GPIO, initializes chip, requests threaded IRQ, and registers input.
- Runtime behavior:
  - IRQ handler repeatedly reads an 11-byte sensor/coordinate block while interrupt remains asserted, translates up to two contacts, filters suspicious near-duplicate dual-touch data, assigns MT slots, and reports frame sync.
- Risks:
  - `bu21013_read_block_data()` converts repeated short/failed reads into a generic `-EINVAL`, losing transport detail.
  - No explicit slot release path is emitted when `finger_down_count` becomes zero; behavior depends on `input_mt_sync_frame()` / `DROP_UNUSED`.
  - Resume must fully re-enable regulator and rerun chip init if wakeup is not used, so init sequence correctness is critical.
- Study notes: good example of a register-heavy bring-up sequence plus modern MT slot assignment from unordered 2-contact reports.

## `sources/bpf-next/drivers/input/touchscreen/bu21029_ts.c`
- Purpose: Rohm BU21029 resistive touchscreen driver using periodic autoscan, pressure calculation, regulator/reset control, and timer-based pen-up detection.
- Important symbols/config:
  - Datasheet-derived register comments are embedded inline, making this file unusually self-documenting.
  - `BU21029_AUTOSCAN` starts continuous conversion; `struct bu21029_ts_data` stores plate resistance and touchscreen transform properties.
  - `bu21029_touch_report()` reconstructs 12-bit X/Y/Z1/Z2 and computes pressure resistance from `x_plate_ohms`.
- Dependencies/integration:
  - Uses SMBus byte and block ops, regulator, optional reset GPIO, timers, touchscreen property parsing, and threaded IRQs.
  - Probe requires `rohm,x-plate-ohms`, allocates a simple single-touch input device with pressure, and requests IRQ with `IRQF_NO_AUTOEN`; hardware is only powered/configured on `input->open`.
- Runtime behavior:
  - `start_chip()` powers regulator, deasserts reset, validates hardware ID `0x0229`, writes a fixed init table, starts autoscan, then enables IRQ.
  - IRQ reads one 8-byte sample block, reports touch if pressure is valid, and refreshes a pen-up timer.
- Risks:
  - Pressure reporting inverts the resistance (`max_pressure - rz`), so correct user-visible semantics depend on pressure range configuration and controller physics matching that assumption.
  - Resume/suspend only manage hardware when the device is not configured as a wake source; wake-capable semantics are delegated to the platform.
- Study notes: concise reference for a “start on input-open, stop on close” resistive controller with explicit datasheet mapping in comments.

## `sources/bpf-next/drivers/input/touchscreen/chipone_icn8318.c`
- Purpose: small I2C multitouch driver for ChipOne ICN8318 with wake GPIO and simple suspend-to-hibernate behavior.
- Important symbols/config:
  - `ICN8318_REG_TOUCHDATA` returns a packed `struct icn8318_touch_data` with up to 5 contacts.
  - Touch activity is inferred from event codes via `icn8318_touch_active()`.
  - Power register supports active/monitor/hibernate modes, but the driver only explicitly uses hibernate on stop.
- Dependencies/integration:
  - Uses raw `i2c_transfer`, input MT slots, touchscreen property parsing, GPIO wake line, OF matching, and simple PM.
  - Probe requires IRQ and a `wake` GPIO, parses touchscreen size/orientation properties, initializes 5 MT slots, requests threaded IRQ, stops the device initially, then registers input.
- Runtime behavior:
  - `start()` enables IRQ and asserts wake GPIO.
  - IRQ handler fetches one touch-data frame, ignores unsupported softbutton events, reports active slots, and syncs the MT frame.
- Risks:
  - Softbutton support is explicitly ignored because there is no binding-to-keycode mapping; such events are dropped.
  - `icn8318_read_touch_data()` returns the raw `i2c_transfer()` count; probe/IRQ only treat `< 0` as failure, so partial transfer semantics rely on bus-core guarantees.
- Study notes: this is one of the cleanest “modern MT slots + touchscreen_parse_properties” examples in the group.

## `sources/bpf-next/drivers/input/touchscreen/chipone_icn8505.c`
- Purpose: I2C multitouch driver for ChipOne ICN8505 with mandatory firmware upload support through a separate programming-mode transport.
- Important symbols/config:
  - Normal-mode registers use 16-bit addresses; programming mode uses I2C address `0x30` and 24-bit register addresses.
  - `struct icn8505_touch_data` carries up to 10 contacts plus a softbutton field mapped to `KEY_LEFTMETA`.
  - Firmware upload logic centers on `icn8505_try_fw_upload()` and `icn8505_upload_fw()`.
- Dependencies/integration:
  - Uses raw `i2c_transfer`, ACPI subsystem IDs for firmware naming, firmware loader, CRC32, input MT slots, touchscreen property parsing, and PM.
  - Probe requires IRQ, derives firmware name `chipone/icn8505-<subsys>.fw`, uploads firmware if necessary, reads resolution from config space, sets MT axes, and registers IRQ/input.
- Runtime behavior:
  - Firmware upload enters programming mode with magic writes, streams firmware to SRAM in 32-byte chunks, verifies uploaded length and CRC from controller registers, then boots from SRAM.
  - Resume re-runs firmware upload before re-enabling IRQ.
  - IRQ handler reads one packed contact frame and reports MT slots plus an optional meta-key softbutton.
- Risks:
  - Heavy reliance on firmware availability and correctness; device usability depends on successful upload at probe and resume.
  - Programming-mode register sequence is intentionally “magic number” based from vendor code, so maintainability/debuggability is weak.
  - ACPI-derived firmware naming means deployment is platform-specific; missing per-subsystem blobs hard-fail probe.
- Study notes: this file is the clearest contrast with `icn8318.c`: same vendor family, but substantially more complex because firmware transport is part of normal bring-up.
