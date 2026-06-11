## `sources/bpf-next/drivers/input/touchscreen/ts4800-ts.c`
- Purpose: platform/input driver for the Technologic TS-4800 touchscreen, using memory-mapped X/Y sample registers plus a syscon bit to enable/disable hardware.
- Important symbols: `POLL_INTERVAL` is 3 ms, `DEBOUNCE_COUNT` is 1, coordinates are derived from inverted 12-bit samples in `ts4800_ts_poll()`, and pen state comes from `PENDOWN_MASK` in the X register.
- Configuration/dependencies: DT requires a `syscon` phandle with offset and bit index; probe also needs one MMIO resource. It depends on `regmap`, `syscon`, `platform_device`, and input polling.
- Integration role: registers a polled `input_dev` with `BTN_TOUCH`, `ABS_X`, and `ABS_Y`; `open`/`close` toggle the syscon control bit.
- Risks/study notes: coordinate decoding is hardware-specific (`(~sample >> 4) & MAX_12BIT`), debounce is minimal, and there is no pressure reporting or IRQ path.

## `sources/bpf-next/drivers/input/touchscreen/tsc2004.c`
- Purpose: thin I2C transport wrapper for the shared `tsc200x` touchscreen core.
- Important symbols: `tsc2004_input_id`, `tsc2004_cmd()` builds the command byte with `TSC200X_CMD | TSC200X_CMD_12BIT | cmd`, and `tsc2004_probe()` passes an I2C regmap plus command callback into `tsc200x_probe()`.
- Dependencies: `i2c_smbus_write_byte()`, `devm_regmap_init_i2c()`, and shared exports from `tsc200x-core.h`.
- Integration role: binds `compatible = "ti,tsc2004"` / `i2c_device_id "tsc2004"` and exposes the common sysfs groups and PM ops from the core.
- Risks/study notes: nearly all behavior lives in `tsc200x-core.c`; transport failures surface only through the command callback and regmap init.

## `sources/bpf-next/drivers/input/touchscreen/tsc2005.c`
- Purpose: SPI transport wrapper for the shared `tsc200x` core.
- Important symbols: `tsc2005_cmd()` sends a 1-byte SPI command, `tsc2005_probe()` forces `SPI_MODE_0`, 8-bit words, and defaults `max_speed_hz` to `TSC2005_SPI_MAX_SPEED_HZ` if unset.
- Dependencies: SPI core, `devm_regmap_init_spi()`, and `tsc200x_probe()`.
- Integration role: binds `compatible = "ti,tsc2005"` / SPI alias `spi:tsc2005` and reuses `tsc200x_groups` + `tsc200x_pm_ops`.
- Risks/study notes: transport setup is the only chip-specific logic here; incorrect board SPI speed/mode will break the otherwise shared core path.

## `sources/bpf-next/drivers/input/touchscreen/tsc2007.h`
- Purpose: shared register/command definitions and core state for the TSC2007 family.
- Important symbols: command macros like `READ_X`, `READ_Y`, `PWRDOWN`; `struct ts_event` for x/y/z samples; `struct tsc2007` holding input state, GPIO/IRQ hooks, filtering properties, and the `mlock` used to serialize touchscreen and IIO reads.
- Dependencies: input touchscreen helpers, I2C client ownership, optional GPIO pendown sensing, and optional IIO support.
- Integration role: declares `tsc2007_xfer()`, `tsc2007_calculate_resistance()`, `tsc2007_is_pen_down()`, and the optional `tsc2007_iio_configure()` hook.
- Risks/study notes: the header shows the split between input reporting and optional raw/IIO access; the IIO hook compiles to a no-op when `CONFIG_TOUCHSCREEN_TSC2007_IIO` is off.

## `sources/bpf-next/drivers/input/touchscreen/tsc2007_core.c`
- Purpose: full I2C/input driver for TSC2007 controllers, supporting threaded IRQ sampling, optional polling between pen-down checks, optional platform data, and optional IIO side integration.
- Important symbols/config: `tsc2007_xfer()` decodes the controller’s byte-swapped 12-bit read format; `tsc2007_soft_irq()` loops while pen is down, reads X/Y/Z1/Z2 under `mlock`, computes resistance with `tsc2007_calculate_resistance()`, and reports `BTN_TOUCH`/`ABS_PRESSURE`; DT/device properties include `ti,max-rt`, `ti,fuzzx`, `ti,fuzzy`, `ti,fuzzz`, `ti,poll-period`, and required `ti,x-plate-ohms`.
- Dependencies: `i2c_smbus_read_word_data()`, input/touchscreen helpers, optional GPIO pendown input, optional `platform_data/tsc2007.h`, and optional `tsc2007_iio.c`.
- Integration role: creates the input device, requests the threaded IRQ if present, powers down the ADC into PENIRQ mode on open/probe, and optionally registers IIO channels after input registration.
- Risks/study notes: if there is no pendown callback, pen-up fallback relies on pressure going to zero; pressure is inverted to `max_rt - rt` before reporting; hardware init/exit hooks from platform data are supported but entirely board-defined.

## `sources/bpf-next/drivers/input/touchscreen/tsc2007_iio.c`
- Purpose: optional IIO companion exposing raw TSC2007 measurements and derived resistance through standard IIO channels.
- Important symbols: `tsc2007_iio_channel[]` defines X/Y/Z1/Z2/AUX/RT/PEN/TEMP0/TEMP1 channels; `tsc2007_read_raw()` reads controller values under `tsc->mlock` and always powers the ADC back down with `PWRDOWN`.
- Dependencies: IIO core plus the shared TSC2007 functions/macros from `tsc2007.h`.
- Integration role: `tsc2007_iio_configure()` allocates/registers a direct-mode IIO device and attaches it to the touchscreen device.
- Risks/study notes: raw reads share the same hardware as the IRQ path, so the mutex is essential; only `IIO_CHAN_INFO_RAW` is supported, and there is no scaling metadata.

## `sources/bpf-next/drivers/input/touchscreen/tsc200x-core.c`
- Purpose: shared core for TSC2004/TSC2005 controllers, covering input reporting, pressure computation, pen-up timing, reset/ESD recovery, sysfs selftest, and suspend/resume handling.
- Important symbols/config: exported `tsc200x_regmap_config`; `tsc200x_irq_thread()` bulk-reads `X/Y/Z1/Z2`, filters invalid/stale samples, computes pressure from `x * (z2 - z1) / z1`, updates pen state, and rearms `penup_timer`; DT properties include `ti,x-plate-ohms`, `ti,esd-recovery-timeout-ms`, and `wakeup-source`; optional `reset` GPIO and `vio` regulator are required by probe logic.
- Dependencies: `regmap`, `input/touchscreen`, IRQ threading, timers, delayed work, GPIO, regulators, PM core.
- Integration role: `tsc200x_probe()` is called by the bus-specific wrappers, sets up the shared input device and IRQ, exports `tsc200x_groups` for sysfs `selftest`, and exports `tsc200x_pm_ops`.
- Risks/study notes: `tsc200x_start_scan()`/`stop_scan()` do not check return values from register writes or command callbacks; stale-sample suppression on first pen-down is SPI-oriented but shared by both buses; ESD recovery depends on reset GPIO presence and a valid watchdog timeout.

## `sources/bpf-next/drivers/input/touchscreen/tsc200x-core.h`
- Purpose: shared register, bitfield, default-value, and API definitions for the TSC200x family.
- Important symbols: command bits (`TSC200X_CMD_*`), register offsets (`TSC200X_REG_*`), configuration defaults (`TSC200X_CFR*_INITVALUE`), touch defaults (`MAX_12BIT`, fuzz, resistor, SPI max speed, pen-up timeout), and exported interfaces `tsc200x_regmap_config`, `tsc200x_pm_ops`, `tsc200x_groups`, `tsc200x_probe()`.
- Dependencies/integration: consumed by `tsc2004.c`, `tsc2005.c`, and `tsc200x-core.c`.
- Study notes: this header is the authoritative map for controller programming and for what the wrappers must provide to the core.

## `sources/bpf-next/drivers/input/touchscreen/tsc40.c`
- Purpose: serio/RS232 driver for TSC-40-compatible serial touchscreens, also noted as compatible with TSC-10 and TSC-25.
- Important symbols: fixed `PACKET_LENGTH` of 5 bytes, `tsc_interrupt()` state machine for packet sync/validation, and `tsc_process_data()` extracting 10-bit X/Y from split fields.
- Dependencies: serio core and standard input reporting.
- Integration role: exposes one input device with `BTN_TOUCH`, `ABS_X`, and `ABS_Y`; connect/open comes through `serio_open()`, disconnect unregisters input and closes serio.
- Risks/study notes: protocol handling is minimal and packet-loss recovery is just index reset; there is no pressure, multitouch, or explicit debounce.

## `sources/bpf-next/drivers/input/touchscreen/usbtouchscreen.c`
- Purpose: large generic USB touchscreen driver supporting many unrelated vendor protocols behind a shared `usbtouch_device_info` abstraction.
- Important symbols/config: module params `swap_xy` and `hwcalib_xy`; `struct usbtouch_device_info` provides protocol hooks (`get_pkt_len`, `read_data`, `alloc/init/exit`, `irq_always`); `usbtouch_process_pkt()` performs common reporting; `usbtouch_process_multi()` handles variable-length packet streams when `MULTI_PACKET` is enabled; `usbtouch_probe()` builds the URB/input device and dispatches to per-device hooks.
- Dependencies: USB core, USB input helpers, autosuspend/PM, optional sysfs group for 3M firmware revision, and many `CONFIG_TOUCHSCREEN_USB_*` feature guards controlling compiled protocol tables.
- Integration role: one module binds many USB IDs, normalizes them into a common single-touch input model with optional pressure, and keeps always-on URBs for devices marked `irq_always`.
- Risks/study notes: protocol diversity is the main complexity/risk; packet parsers are all custom and conditionally compiled, `irq_always` trades bandwidth for device liveness, and some devices expose only partial semantics despite being funneled through one shared reporting path.

## `sources/bpf-next/drivers/input/touchscreen/wacom_i2c.c`
- Purpose: I2C driver for Wacom Penabled EMR digitizers.
- Important symbols: `wacom_query_device()` issues a feature-report-style transfer to fetch max X/Y, max pressure, and firmware version; `wacom_i2c_irq()` parses tip/barrel/eraser/proximity bits plus X/Y/pressure and chooses `BTN_TOOL_PEN` vs `BTN_TOOL_RUBBER`.
- Dependencies: plain I2C transfers, threaded IRQs, input core.
- Integration role: probe queries device capabilities before allocating the input device, then registers pen keys and absolute axes and leaves IRQ disabled until `open()`.
- Risks/study notes: PM handlers unconditionally disable/enable the IRQ, so suspend/open ordering is worth checking; runtime data format is assumed to match the static 19-byte buffer layout used here.

## `sources/bpf-next/drivers/input/touchscreen/wacom_w8001.c`
- Purpose: serio driver for Wacom W8001 serial pen/touch devices, supporting pen, single-finger touch, and some two-finger touch models.
- Important symbols/config: packet lengths vary by device (`W8001_PKTLEN_*`); `w8001_interrupt()` multiplexes pen packets, touch packets, control/query responses, and 2-finger packets; `w8001_command()` sends serial commands and waits for `W8001_QUERY_PACKET`; `w8001_setup_pen()` and `w8001_setup_touch()` discover capabilities and configure one or two input devices.
- Dependencies: serio, input multitouch, completion/mutex synchronization.
- Integration role: probe opens serio, probes pen and touch capabilities independently, and may register separate pen and touch input devices sharing one backend object and one `open_count`.
- Risks/study notes: eraser vs side-button-2 is inferred heuristically from the same bit; touch coordinates may be scaled to pen ranges for consistency; command/response traffic is interleaved with normal interrupt parsing.

## `sources/bpf-next/drivers/input/touchscreen/wdt87xx_i2c.c`
- Purpose: Weida WDT87xx multitouch I2C driver with substantial in-driver firmware/config update support.
- Important symbols/config: HID-like feature/descriptor helpers (`wdt87xx_get_desc`, `get_string`, `get_feature`, `set_feature`), firmware RIFF/WHIF chunk parsing, page-wise flash programming with checksum verification, sysfs attributes `config_csum`, `fw_version`, `plat_id`, `update_config`, `update_fw`, and MT report parsing from fixed v1 packet layouts.
- Dependencies: I2C, firmware loader, ACPI (`WDHT0001`), threaded IRQs, input MT direct mode, sysfs attribute groups.
- Integration role: probe fetches controller parameters, creates a 10-slot MT input device, and exposes userspace-triggered firmware/config flashing through sysfs store methods.
- Risks/study notes: firmware updates are side-effectful on any sysfs write payload, rely on timing delays and IRQ suppression, and validate config chunks less strictly than firmware chunks; event parsing appears hard-wired to the v1/raw 74-byte format despite legacy constants also being present.

## `sources/bpf-next/drivers/input/touchscreen/wm831x-ts.c`
- Purpose: touchscreen driver for the WM831x PMIC-integrated touchscreen controller.
- Important symbols/config: dual-IRQ state machine with `wm831x_ts_pen_down_irq()` and `wm831x_ts_data_irq()`, plus `pd_data_work` that flips which IRQ is enabled; platform data may override IRQ numbers/flags, pressure enablement, five-wire mode, and current selection (`isel`).
- Dependencies: WM831x MFD register/IRQ APIs, platform data from the parent PMIC device, threaded IRQs, input core.
- Integration role: input `open()` enables the touch block and conversions, data IRQ reports X/Y/(pressure), pen-down IRQ switches the controller into sample mode, and `close()` tears the controller back to pen-detect state.
- Risks/study notes: correctness depends on the PD<->DATA IRQ handoff workqueue; five-wire mode disables pressure by construction; resource management is manual `request_threaded_irq()`/`free_irq()` rather than devm.

## `sources/bpf-next/drivers/input/touchscreen/wm9705.c`
- Purpose: WM9705-specific codec backend for the generic `wm97xx` touchscreen framework.
- Important symbols/config: module params `pil`, `pressure`, `delay`, `pdd`, `mask`; `wm9705_phy_init()` programs digitiser registers and mutes AUX/VIDEO because they share touchscreen pins; `wm9705_poll_sample()` and `wm9705_poll_touch()` implement polling-mode ADC reads; `wm9705_acc_enable()` configures continuous mode.
- Dependencies: AC97 register access via `wm97xx` core and codec callback struct `wm97xx_codec_drv`.
- Integration role: exports `wm9705_codec` so `wm97xx-core.c` can select it after codec-ID detection.
- Risks/study notes: module parameters are global, not per-device; pressure support is disabled by `pil == 0`; timeout/pen-up handling is codec-specific but feeds generic `RC_*` flow in the core.

## `sources/bpf-next/drivers/input/touchscreen/wm9712.c`
- Purpose: WM9712-specific backend for the shared `wm97xx` core, adding more panel/ADC options than WM9705.
- Important symbols/config: global module params `rpu`, `pil`, `pressure`, `delay`, `five_wire`, `mask`, `coord`; `wm9712_phy_init()` configures pull-up resistance, optional 5-wire mode, optional mask pin on GPIO4, and WAIT/coordinate-polling mode; `wm9712_poll_coord()` supports combined X/Y(/P) reads.
- Dependencies: AC97 access through `wm97xx`, shared RC flow, and WM9712-specific register bits/macros from `linux/wm97xx.h`.
- Integration role: exports `wm9712_codec` callbacks for the core to use when vendor ID indicates WM9712.
- Risks/study notes: 5-wire mode disables usable pressure sampling; coordinate polling and per-sample polling are both supported, which broadens behavior differences behind one generic core.

## `sources/bpf-next/drivers/input/touchscreen/wm9713.c`
- Purpose: WM9713-specific codec backend for `wm97xx`, with a different digitiser register layout from WM9705/WM9712.
- Important symbols/config: same broad module parameter family as WM9712 (`rpu`, `pil`, `pressure`, `delay`, `five_wire`, `mask`, `coord`), but `wm9713_phy_init()` programs `DIG1/DIG2/DIG3`; `wm9713_poll_sample()` must translate generic `WM97XX_ADCSEL_*` values into WM9713 channel bits; `wm9713_acc_enable()` sets continuous conversion mode.
- Dependencies: `wm97xx` core and WM9713-specific AC97 register definitions.
- Integration role: exports `wm9713_codec` so the common core can handle WM9713 devices with the right register programming rules.
- Risks/study notes: ADC channel mapping is more indirect here, so bad assumptions in generic callers would be costly; power gating interacts with `AC97_EXTENDED_MID` in both this file and the core.

## `sources/bpf-next/drivers/input/touchscreen/wm97xx-core.c`
- Purpose: common framework for WM9705/WM9712/WM9713 touchscreen codecs, including input registration, pen IRQ/polling logic, AUX ADC access, GPIO helpers, machine-specific ops, battery subdevice creation, and PM.
- Important symbols/config: module params `abs_x`, `abs_y`, `abs_p`; exported helpers `wm97xx_reg_read/write()`, `wm97xx_read_aux_adc()`, GPIO helpers, suspend-mode configuration, and machine-op registration; `wm97xx_ts_reader()` drives recurring polling through `RC_VALID/RC_PENUP/RC_AGAIN`; `_wm97xx_probe()` selects `wm9705_codec`, `wm9712_codec`, or `wm9713_codec` by AC97 vendor ID.
- Dependencies: AC97 bus or MFD platform path, workqueues, input core, optional machine ops callbacks, and optional battery/touch child platform devices.
- Integration role: this is the real owner of the input device and runtime sampling policy; codec-specific files only provide sampling/programming callbacks.
- Risks/study notes: behavior depends heavily on global module params and optional machine ops; suspend/resume sometimes bypasses cached writes intentionally; pen IRQ fallback to polling is built in if IRQ setup is absent or fails.

## `sources/bpf-next/drivers/input/touchscreen/zet6223.c`
- Purpose: I2C multitouch driver for Zeitec ZET6223-class panels.
- Important symbols/config: power sequencing via `vio` and `vcc` regulators, `zet6223_query_device()` using `ZET6223_CMD_INFO`, and `zet6223_irq()` parsing a valid packet header plus per-finger nibble-packed X/Y coordinates.
- Dependencies: regulators, I2C, input MT direct mode, touchscreen property parsing.
- Integration role: probe powers the chip, reads max X/Y and finger count, allocates MT slots equal to the reported finger count, requests IRQ, and leaves IRQ disabled until input `open()`.
- Risks/study notes: the ISR only reports active slots from the bitmask and relies on MT frame sync plus `INPUT_MT_DROP_UNUSED` for releases; no pressure/width is reported.

## `sources/bpf-next/drivers/input/touchscreen/zforce_ts.c`
- Purpose: I2C driver for Neonode zForce touch controllers, using a framed command/response protocol plus unsolicited notifications.
- Important symbols/config: command helpers (`zforce_command_wait()`, `zforce_resolution()`, `zforce_scan_frequency()`, `zforce_setconfig()`), boot notification handling, `zforce_touch_event()` for up to two contacts, and a split IRQ/IRQ-thread model where the thread drains packets until the level GPIO deasserts.
- Dependencies: I2C, optional reset/IRQ GPIOs, regulator `vdd`, input MT, touchscreen properties, PM wakeup support.
- Integration role: probe resets/powers the device, waits for boot complete, fetches firmware version via `COMMAND_STATUS`, configures MT slots, and uses input open/close plus suspend/resume to start/stop sensing.
- Risks/study notes: only one outstanding command is tracked via `command_waiting`; suspend logic is subtle because wakeup-source mode may start the device even when input is closed; there is legacy GPIO-property compatibility code alongside the newer named-GPIO path.

## `sources/bpf-next/drivers/input/touchscreen/zinitix.c`
- Purpose: I2C multitouch driver for Zinitix BT4xx/BT5xx/AT100 family capacitive controllers.
- Important symbols/config: register helpers (`zinitix_read_data`, `zinitix_write_u16`, `zinitix_write_cmd`), startup sequence in `zinitix_send_power_on_sequence()`, controller init in `zinitix_init_touch()`, and IRQ parsing of `struct touch_event` plus optional capacitive button events from a chip-specific icon-status register.
- Dependencies: regulators (`vcca`/`vdd` or legacy `vdd`/`vddo` naming), I2C, input MT, optional `linux,keycodes`, DT property `zinitix,mode`, and touchscreen property parsing.
- Integration role: probe initializes regulators, IRQ, optional key mappings, and input device; actual hardware bring-up happens on input open or resume via `zinitix_start()`.
- Risks/study notes: only touch mode `2` is accepted despite the register set suggesting multiple modes; max supported fingers are hard-coded to 5 in the event struct and slot count; error handling still clears interrupt status after IRQ failures, which is safe for liveness but can mask repeated faults.

## `sources/bpf-next/drivers/input/vivaldi-fmap.c`
- Purpose: tiny helper module for exposing ChromeOS Vivaldi keyboard function-row physical mappings via sysfs formatting.
- Important symbols: `vivaldi_function_row_physmap_show()` iterates `data->function_row_physmap` and emits space-separated 2-digit hex values.
- Dependencies: `struct vivaldi_data` from `linux/input/vivaldi-fmap.h` and `sysfs_emit_at()`.
- Integration role: exported helper for other keyboard/input drivers to reuse rather than duplicating sysfs formatting logic.
- Risks/study notes: no validation beyond `num_function_row_keys`; this is a formatting helper, not a parser or policy owner.

## `sources/bpf-next/drivers/interconnect/Kconfig`
- Purpose: top-level Kconfig menu for the on-chip interconnect subsystem.
- Important symbols/config: `INTERCONNECT` gates the whole framework; vendor submenus are sourced from `imx`, `mediatek`, `qcom`, and `samsung`; optional configs are `INTERCONNECT_CLK` and `INTERCONNECT_KUNIT_TEST`.
- Dependencies: `INTERCONNECT_CLK` depends on `COMMON_CLK`; `INTERCONNECT_KUNIT_TEST` depends on `KUNIT` and defaults to `KUNIT_ALL_TESTS`.
- Integration role: this file controls whether the generic interconnect core, provider drivers, clock wrapper, and KUnit tests are visible to the build.
- Risks/study notes: only build-time wiring is visible here; no provider selection beyond the sourced vendor subtrees is shown in this prompt.

## `sources/bpf-next/drivers/interconnect/Makefile`
- Purpose: build rules for the interconnect subsystem.
- Important symbols/config: `icc-core-objs := core.o bulk.o debugfs-client.o`; `obj-$(CONFIG_INTERCONNECT)` builds `icc-core.o`; vendor directories are tied to their `CONFIG_INTERCONNECT_*` symbols; `icc-clk.o` and `icc-kunit.o` are optional add-ons.
- Dependencies: the `core.o` compile gets `-I$(src)` through `CFLAGS_core.o`.
- Integration role: this is the concrete mapping from Kconfig selections to built objects and subdirectories.
- Risks/study notes: the file makes it clear the generic core is multi-object and always built as one aggregate `icc-core.o`; no other test or debug objects are visible beyond `debugfs-client.o` and the optional KUnit target.
