## `sources/bpf-next/drivers/input/misc/da7280.c`
- Purpose/flow: I2C regmap haptics driver for Dialog DA7280 that exposes Linux force-feedback input; it supports `FF_CONSTANT` and `FF_PERIODIC` across `DRO`, `PWM`, `RTWM`, and `ETWM` modes, uses a workqueue to activate/deactivate the actuator, and uses IRQs to clear sequence/warning faults and update completion state.
- Key symbols/config/deps/study: `struct da7280_haptic` caches mode, gain, waveform RAM, GPI routing, and suspend state; device properties are all `dlg,*` (`actuator-type`, op modes, voltage/current/impedance, resonant freq, GPI setup, `mem-array`); dependencies are `regmap`, `pwm`, `input FF`, property API, and threaded IRQs. Important study point: `custom_len` is overloaded (`2` = `PS_SEQ_ID/LOOP`, `3` = GPI sequence select, larger = raw waveform bytes), and waveform writes are only allowed when inactive and memory-unlocked.

## `sources/bpf-next/drivers/input/misc/da9052_onkey.c`
- Purpose/flow: Platform onkey driver for the DA9052 PMIC; on IRQ it reads `DA9052_STATUS_A_REG`, reports `KEY_POWER`, and reschedules delayed work because the hardware only interrupts on assertion, not release.
- Key symbols/config/deps/study: `struct da9052_onkey`, `da9052_onkey_query()`, `DA9052_IRQ_NONKEY`, and a 50 ms `delayed_work` loop are the core pieces; it depends on the DA9052 MFD APIs plus the input core. Risk/study note: button release timing is synthetic and polling-based, so behavior depends on PMIC status-bit semantics rather than separate release interrupts.

## `sources/bpf-next/drivers/input/misc/da9055_onkey.c`
- Purpose/flow: DA9055 onkey platform driver; IRQ reports `KEY_POWER` press immediately, then delayed work polls `DA9055_REG_STATUS_A` until `DA9055_NOKEY_STS` clears and reports release.
- Key symbols/config/deps/study: `struct da9055_onkey`, `da9055_onkey_query()`, `request_threaded_irq(... IRQF_TRIGGER_HIGH | IRQF_ONESHOT ...)`, and a 10 ms delayed poll are central; it depends on the DA9055 MFD core and input subsystem. Risk/study note: probe and remove derive the IRQ differently (`platform_get_irq_byname()` vs. `regmap_irq_get_virq()`), which is worth tracing against the parent MFD registration.

## `sources/bpf-next/drivers/input/misc/da9063_onkey.c`
- Purpose/flow: Shared onkey driver for DA9063/DA9062/DA9061; IRQ classifies short vs. long press, delayed work polls for release, and fault-log handling can clear `KEY_RESET` then issue a PMIC shutdown command.
- Key symbols/config/deps/study: `struct da906x_chip_config` abstracts register/mask differences, `da9063_poll_on()` handles release and shutdown sequencing, and `dlg,disable-key-power` changes long-press behavior; dependencies are `regmap`, `devm_delayed_work_autocancel`, platform IRQs, wake IRQ support, and input. Study note: integration is via OF match data plus parent regmap, not chip-specific code duplication.

## `sources/bpf-next/drivers/input/misc/drv260x.c`
- Purpose/flow: TI DRV260x I2C haptics driver exposing memless `FF_RUMBLE`; workqueue powers the chip via GPIO/regulator, switches to real-time playback, and writes amplitude, while init performs either autocalibration or no-cal startup patches depending on configured mode.
- Key symbols/config/deps/study: `struct drv260x_data`, `drv260x_init()`, reg-sequence tables for LRA/ERM calibration, and device properties `mode`, `library-sel`, `vib-rated-mv`, `vib-overdrive-mv` drive configuration; it depends on `regmap`, `regulator`, optional enable GPIO, and input FF. Risk/study note: `drv260x_haptics_play()` overwrites `haptics->mode` with `DRV260X_LRA_NO_CAL_MODE`, so the meaning of the mode field after probe is worth tracing carefully.

## `sources/bpf-next/drivers/input/misc/drv2665.c`
- Purpose/flow: Simple DRV2665 I2C haptics driver that exposes memless rumble and, when triggered, writes a fixed sine waveform into the device FIFO if the FIFO is empty.
- Key symbols/config/deps/study: `drv2665_sine_wave_form`, `drv2665_worker()`, `DRV2665_STATUS/FIFO`, and a tiny init patch (`CTRL_2` idle timeout, `CTRL_1` gain) define most behavior; it depends on `regmap`, `regulator`, and input FF. Risk/study note: playback ignores effect magnitude entirely, and the visible code acquires a regulator but never enables it, so real power sequencing likely depends on hardware assumptions outside this file.

## `sources/bpf-next/drivers/input/misc/drv2667.c`
- Purpose/flow: DRV2667 I2C haptics driver using the chip’s paged RAM waveform engine; probe programs page-1 waveform RAM, playback updates amplitude and toggles the `GO` bit, and one cached frequency/page pair controls waveform generation.
- Key symbols/config/deps/study: `drv2667_set_waveform_freq()`, `drv2667_page1_init`, page register `DRV2667_PAGE`, and `struct drv2667_data { page, magnitude, frequency; }` are the key pieces; it depends on `regmap`, `regulator`, and memless input FF. Risk/study note: rumble magnitude is written directly into `RAM_AMP` and the regulator is again only acquired, not visibly enabled.

## `sources/bpf-next/drivers/input/misc/e3x0-button.c`
- Purpose/flow: Minimal Ettus E3x0 platform power-button driver with separate press and release IRQs mapped directly to `KEY_POWER`; press also emits a wakeup event.
- Key symbols/config/deps/study: `e3x0_button_press_handler()`, `e3x0_button_release_handler()`, named IRQs `"press"`/`"release"`, OF compatible `"ettus,e3x0-button"`, and simple PM wake enable/disable on the press IRQ; it depends on devm input/IRQ helpers only. Risk/study note: there is no debounce or state validation, so correctness is delegated entirely to the platform IRQ wiring.

## `sources/bpf-next/drivers/input/misc/gpio-beeper.c`
- Purpose/flow: Generic platform beeper driver exposing `EV_SND/SND_BELL`; input events update a boolean and a workqueue toggles one output GPIO.
- Key symbols/config/deps/study: `gpio_beeper_event()`, `gpio_beeper_work()`, `gpio_beeper_toggle()`, and a single GPIO acquired with `devm_gpiod_get(... GPIOD_OUT_LOW)` define the implementation; it depends on the input sound-event path and gpiod. Study note: it is strictly on/off, with no frequency generation, and workqueue indirection exists to allow sleeping GPIO operations.

## `sources/bpf-next/drivers/input/misc/gpio-vibra.c`
- Purpose/flow: GPIO-backed vibrator driver exposing memless `FF_RUMBLE`; play requests are reduced to on/off and serviced in a workqueue that enables a regulator and asserts the enable GPIO.
- Key symbols/config/deps/study: `struct gpio_vibrator`, `gpio_vibrator_start()/stop()`, mandatory `"vcc"` regulator plus `"enable"` GPIO, and PM ops that stop/restart the motor based on cached `running`; it depends on platform properties, gpiod, regulator, and input FF. Risk/study note: magnitude is discarded after nonzero detection, so this is a binary vibrator backend.

## `sources/bpf-next/drivers/input/misc/gpio_decoder.c`
- Purpose/flow: Polling platform input driver that reads multiple GPIO lines as a binary-encoded number and reports the decoded value as one absolute axis.
- Key symbols/config/deps/study: `gpio_decoder_get_gpios_state()`, `gpiod_get_array_value_cansleep()`, `input_setup_polling()`, and properties `linux,axis` plus optional `decoder-max-value` are the main configuration points; it depends on GPIO array descriptors, bitmap helpers, and polled input. Risk/study note: it enforces `2..31` GPIOs, does no debounce, and the default axis max is the full bit-width range rather than a validated subset.

## `sources/bpf-next/drivers/input/misc/hisi_powerkey.c`
- Purpose/flow: Hisilicon PMIC powerkey driver mapping named IRQs `"down"`, `"up"`, and `"hold 4s"` to `KEY_POWER` press/release and a toggle-style `KEY_RESTART` event.
- Key symbols/config/deps/study: `hi65xx_irq_info[]` drives probe-time IRQ registration, wake handling uses `pm_wakeup_dev_event()`/`pm_wakeup_event()` with `MAX_HELD_TIME`, and integration is a plain platform driver plus input device. Risk/study note: the restart path toggles based on the current input key bitmap rather than explicit hardware press/release pairs.

## `sources/bpf-next/drivers/input/misc/hp_sdc_rtc.c`
- Purpose/flow: Legacy HP SDC + MSM-58321 RTC support module; it builds `hp_sdc_transaction` sequences to read BBRTC and i8042 timers and exposes the results through `/proc/driver/rtc`.
- Key symbols/config/deps/study: `hp_sdc_rtc_do_read_bbrtc()`, `hp_sdc_rtc_read_i8042timer()`, semaphore `i8042tregs`, and `hp_sdc_rtc_proc_show()` dominate the file; dependencies are HP SDC transaction APIs, procfs, and RTC/time helpers rather than the input subsystem. Risk/study note: the driver uses old global/semaphore patterns and returns plain `-1` on many failures, so error semantics are intentionally simple and dated.

## `sources/bpf-next/drivers/input/misc/ibm-panel.c`
- Purpose/flow: I2C slave driver for an IBM operation panel; it buffers an 11-byte command stream from host writes, validates framing/checksum, and translates the third byte into one of three button events.
- Key symbols/config/deps/study: `ibm_panel_i2c_slave_cb()` assembles packets under a spinlock, `ibm_panel_calculate_checksum()` implements the additive checksum, and `linux,keycodes` configures the three reported buttons with defaults `BTN_NORTH/BTN_SOUTH/BTN_SELECT`; it depends on the I2C slave API and input core. Risk/study note: only fixed-size commands are accepted, read requests always return `0xff`, and header validation uses `&&`, meaning rejection happens only if both header bytes are wrong.

## `sources/bpf-next/drivers/input/misc/ideapad_slidebar.c`
- Purpose/flow: Reverse-engineered slidebar driver for certain Lenovo IdeaPads; it talks to fixed I/O ports, installs an i8042 filter to intercept special scan codes, reports `BTN_TOUCH` and `ABS_X`, and exposes a raw `slidebar_mode` sysfs control.
- Key symbols/config/deps/study: `slidebar_pos_get()/mode_get()/mode_set()`, `slidebar_i8042_filter()`, `IDEAPAD_BASE` I/O ports, DMI gating plus `force` module parameter, and manual platform device/driver registration are the important integration points. Risk/study note: the implementation is single-instance global state and depends on undocumented EC/KBC behavior, so the sysfs mode byte is intentionally passed through with minimal interpretation.

## `sources/bpf-next/drivers/input/misc/ims-pcu.c`
- Purpose/flow: Large USB CDC-style driver for IMS Passenger Control Units; in application mode it creates button/gamepad input devices plus a backlight LED, and in bootloader mode it can flash firmware and relaunch the application image.
- Key symbols/config/deps/study: `struct ims_pcu` contains USB endpoints/URBs, command buffers, completions, sysfs state, and optional gamepad/backlight state; `ims_pcu_send_command()`/`ims_pcu_process_data()` implement an STX/DLE/ETX framed protocol; firmware updates use Intel HEX helpers (`request_ihex_firmware`, `ihex_next_binrec`) and bootloader commands (`PROGRAM_DEVICE`, `READ_APP`, `LAUNCH_APP`). Risk/study note: this file mixes manual USB resource management, async firmware flows, sysfs command execution, and application/bootloader disconnect-reconnect behavior, so protocol framing, command completion matching, and the address-adjustment quirk (`addr / 2`) are the critical paths to understand first.

## `sources/bpf-next/drivers/input/misc/iqs269a.c`
- Purpose/flow: Complex Azoteq IQS269A I2C/regmap driver that caches a full configuration image, initializes/calibrates the touch controller, registers one keypad plus up to two slider devices, and reports prox/touch/deep/gesture events from IRQ-driven status reads.
- Key symbols/config/deps/study: `struct iqs269_sys_reg` mirrors the writable register block, `struct iqs269_private` tracks keycodes, slider codes, hall mode, and ATI state, and `iqs269_parse_prop()` consumes many `azoteq,*` properties (channel masks, thresholds, sliders, hall, suspend mode, gesture timing); dependencies are `regmap`, threaded IRQs, input core, sysfs groups, and OF match data that encode OTP options. Risk/study note: register meaning changes under OTP modes (notably touch-hold vs. slider 1), raw slider streaming requires event-mode adjustments, unsolicited register reads require IRQ masking plus `iqs269_irq_wait()`, and keypad registration is intentionally deferred until ATI completion and initial state reporting.
