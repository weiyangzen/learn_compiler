## `sources/bpf-next/drivers/leds/flash/leds-sy7802.c`
- Purpose: I2C flash/torch LED driver for Silergy `SY7802`, exposing one or two DT-defined outputs through `led_classdev_flash`; key state is in `struct sy7802`/`struct sy7802_led`, with register map defaults in `sy7802_regmap_defs`.
- Important symbols/config: `SY7802_REG_ENABLE` mode bits, per-channel torch/flash current masks, fixed timeout/brightness ranges, `SY7802_LED_JOINT` for dual-source aggregate mode, DT parsing via `led-sources`.
- Integration/risks/study notes: depends on `regmap`, `gpiod`, `regulator`, LED flash core; probe enables regulator, allocates flex-array LEDs, registers child nodes, then validates chip ID. Watch the ordering in `sy7802_probe_dt()`/`sy7802_enable()` because register writes happen before the enable GPIO is asserted, and `sy7802_timeout_set()` writes unlocked while most other register updates take `chip->mutex`.

## `sources/bpf-next/drivers/leds/flash/leds-tps6131x.c`
- Purpose: Flash/torch driver for TI `TPS61310/TPS61311`, mapping one composite LED node onto up to three hardware channels and optionally exporting a V4L2 flash device.
- Important symbols/config: register field macros for `REG_0..REG_7`, `tps6131x_timer_configs[]` for discrete flash timeout mapping, `torch_refresh_work` to keep torch mode alive under the 13s watchdog, and `chan1_en/chan2_en/chan3_en` plus per-mode current-step calculations.
- Integration/risks/study notes: depends on `regmap`, optional reset GPIO, LED flash core, and `v4l2_flash`; `tps6131x_parse_node()` validates `led-sources`, current limits, and timeout properties. Study the shared-register locking around `REG_0..REG_3`, the channel-current distribution logic, and the fact that only the first child LED node is consumed.

## `sources/bpf-next/drivers/leds/led-class-flash.c`
- Purpose: Core flash-LED class glue that adds sysfs control and common helpers on top of `struct led_classdev_flash`.
- Important symbols/config: `led_flash_fault_names[]`, sysfs attributes `flash_brightness`, `flash_strobe`, `flash_timeout`, `flash_fault`, and helper wrappers `led_set_flash_*`, `led_get_flash_fault()`, `led_update_flash_brightness()`.
- Integration/risks/study notes: integrates driver-provided `led_flash_ops` with generic LED registration through `led_classdev_flash_register_ext()`. Key behavior is `led_clamp_align()` rounding values to `[min,max]` and `step`; drivers with sparse/nonlinear hardware ranges still need their own snapping logic.

## `sources/bpf-next/drivers/leds/led-class-multicolor.c`
- Purpose: Multicolor LED class support, exposing per-subLED intensities and color indices through sysfs and providing brightness-to-component scaling.
- Important symbols/config: `led_mc_calc_color_components()`, sysfs attrs `multi_intensity` and `multi_index`, and registration helpers `led_classdev_multicolor_register_ext()` / devm variant.
- Integration/risks/study notes: sits on top of core LED registration by setting `LED_MULTI_COLOR` and extra groups. `multi_intensity_store()` trusts input count/order and does not clamp against per-subLED maxima, so effective validation is left to drivers and later brightness application.

## `sources/bpf-next/drivers/leds/led-class.c`
- Purpose: Main LED class registration/lookup layer: creates `/sys/class/leds/*`, handles naming, suspend/resume hooks, lookup tables, and devm registration.
- Important symbols/config: `leds_class`, `brightness`/`max_brightness` sysfs, lookup paths `of_led_get()` and `led_get()`, name collision handling via `led_classdev_next_name()`, and `led_classdev_register_ext()`.
- Integration/risks/study notes: depends on `led-core.c` for runtime ops and `led-triggers.c` when enabled. Study the naming path (`led_compose_name()` from firmware data, then conflict suffixing), the `LED_REJECT_NAME_CONFLICT` behavior, and how `flash_resume` is invoked from generic resume.

## `sources/bpf-next/drivers/leds/led-core.c`
- Purpose: Runtime LED behavior core: brightness setting, deferred work, software blinking, multicolor trigger helpers, default-pattern loading, and name composition support.
- Important symbols/config: ordered work items `set_brightness_work`, software blink timer `blink_timer`, flag-driven state machine in `work_flags`, `led_compose_name()`, and firmware parsing helpers like `led_init_default_state_get()`.
- Integration/risks/study notes: heavily coupled to `led-class.c` and trigger code; supports both non-sleeping and blocking backends. The deferred brightness/blink logic is subtle and concurrency-sensitive, especially the separate handling of `LED_SET_BRIGHTNESS_OFF` vs `LED_SET_BRIGHTNESS`.

## `sources/bpf-next/drivers/leds/led-test.c`
- Purpose: KUnit coverage for LED class registration basics and lookup-table based retrieval.
- Important symbols/config: `led_test_class_register()` checks default `max_brightness`, `brightness_get` initialization, name collision suffixing, and `LED_REJECT_NAME_CONFLICT`; `led_test_class_add_lookup_and_get()` exercises `led_add_lookup()` plus `devm_led_get()`.
- Integration/risks/study notes: depends on KUnit device helpers and the generic LED class only; it is focused on registration/lookup behavior, not blinking, triggers, flash, or power-management paths.

## `sources/bpf-next/drivers/leds/led-triggers.c`
- Purpose: Trigger core for binding LEDs to named event sources, with sysfs selection, registration APIs, and fan-out to attached LEDs.
- Important symbols/config: global `trigger_list`, per-LED `trigger_lock`, sysfs binary attr handlers `led_trigger_read()`/`write()`, `led_trigger_set()`, and broadcast helpers `led_trigger_event()`, `led_trigger_blink()`, `led_mc_trigger_event()`.
- Integration/risks/study notes: integrates with LED class registration and uses RCU plus rwsems for trigger lists. Important study point is activation/deactivation ordering in `led_trigger_set()` to avoid stale work, broken group registration, or use-after-remove behavior.

## `sources/bpf-next/drivers/leds/leds-88pm860x.c`
- Purpose: Platform/MFD-backed driver for six PM860x RGB outputs, registering each color as a plain `led_classdev`.
- Important symbols/config: `struct pm860x_led`, per-port resources `control`/`blink`, current config via `iset`, and shared power gating through `led_power_set()`.
- Integration/risks/study notes: depends on `pm860x` MFD helpers and optional DT child lookup for `marvell,88pm860x-iset`. The off path reads three consecutive control registers to decide when to drop oscillator power; most PMIC register helper return values are ignored, so error propagation is minimal.

## `sources/bpf-next/drivers/leds/leds-acer-a500.c`
- Purpose: Simple EC/regmap LED driver for Acer Iconia A500 power/charge button LEDs.
- Important symbols/config: reset sequence `a500_ec_leds_reset_seq`, per-color one-register enable sequences, and `struct a500_led` cross-link via `other` because hardware lacks independent off controls.
- Integration/risks/study notes: uses parent-provided `KB930` regmap and registers two boolean LEDs with suspend/resume. Turning one LED off resets both and optionally restores the other based on cached software brightness, so hardware state can diverge if something else manipulates the EC.

## `sources/bpf-next/drivers/leds/leds-adp5520.c`
- Purpose: Legacy platform-data driver for ADP5520/ADP5501 PMIC LED outputs.
- Important symbols/config: `struct adp5520_led`, current programming via `adp5520_led_set()` (`value >> 2`), per-LED enable/setup in `adp5520_led_setup()`, and global timing/fade initialization in `adp5520_led_prepare()`.
- Integration/risks/study notes: depends on ADP5520 MFD register helpers and classic `struct led_info` platform data. There is no DT path here; behavior is entirely shaped by platform data flags and LED ordering.

## `sources/bpf-next/drivers/leds/leds-an30259a.c`
- Purpose: I2C/regmap driver for Panasonic `AN30259A`, supporting up to three LEDs with direct brightness and slope-mode blinking.
- Important symbols/config: per-channel `AN30259A_REG_LEDCC`, `REG_SLOPE`, `LEDCNT*` timing registers, 500ms slope resolution, 7.5s max blink period, and `default-state` handling from firmware.
- Integration/risks/study notes: uses `devm_led_classdev_register_ext()` with per-child `reg` addressing and legacy `devicename/default_label` naming. Blink support is hardware-specific and only accepts equal-resolution steps; study `sloping` state because brightness and blink paths share `LED_ON` register bits.

## `sources/bpf-next/drivers/leds/leds-apu.c`
- Purpose: DMI-gated front-panel LED driver for PC Engines APU1, using direct MMIO writes to GPIO bytes.
- Important symbols/config: `apu1_led_profile[]` defines three LEDs, initial brightness defaults, and MMIO offsets; `apu1_led_brightness_set()` writes `APU1_LEDON`/`APU1_LEDOFF` under a spinlock.
- Integration/risks/study notes: this is a singleton-style platform driver with global `apu_led` state and no DT/MFD integration. It manually registers/unregisters LEDs and relies on DMI matching plus platform device self-creation.

## `sources/bpf-next/drivers/leds/leds-ariel.c`
- Purpose: EC-regmap driver for three status LEDs on the Dell Wyse 3020 (“Ariel”).
- Important symbols/config: EC indices `EC_BLUE_LED`/`AMBER`/`GREEN`, status values `OFF/STILL/FADE/BLINK`, `ariel_led_get()`/`set()`, and fixed blink behavior via `ariel_blink_set()`.
- Integration/risks/study notes: depends on parent `ec_ram` regmap and registers three standard LED class devices. Blink is coarse: anything with both delays nonzero becomes a fixed 500ms/500ms hardware blink.

## `sources/bpf-next/drivers/leds/leds-as3668.c`
- Purpose: Minimal I2C SMBus driver for AMS `AS3668`, exposing up to four independent current-controlled LEDs.
- Important symbols/config: chip ID check at `AS3668_CHIP_ID1_REG`, per-channel current mode register packing, `as3668_channel_mode_set()`, and child `reg` selecting current register/mode mask.
- Integration/risks/study notes: uses plain SMBus ops rather than regmap and registers children through `devm_led_classdev_register_ext()`. There is no locking around the read-modify-write of `AS3668_CURR_MODE_REG`, so concurrent brightness updates across channels can race.

## `sources/bpf-next/drivers/leds/leds-aw200xx.c`
- Purpose: Large regmap-based driver for Awinic AW20036/54/72/108 matrix LED controllers, with per-LED fade brightness and optional manual dim override.
- Important symbols/config: paged register layout via `aw200xx_ranges`, per-LED sysfs `dim`, current-limit math around `GCCR`, dynamic `display_rows` derivation from child `reg`, and chip variants in `struct aw200xx_chipdef`.
- Integration/risks/study notes: depends on paged `regmap`, optional `enable` GPIO, and LED child nodes with `led-max-microamp`. Since `regmap` locking is disabled, the driver’s own mutex is essential; the current-limit choice is global and derived from the minimum valid child current request.

## `sources/bpf-next/drivers/leds/leds-aw2013.c`
- Purpose: Regmap/regulator-backed driver for Awinic `AW2013`, supporting three LEDs with brightness and hardware blink timing.
- Important symbols/config: power/reset through `AW2013_RSTR` and `GCR`, channel enable `LCTR`, blink timing registers `LEDT0..2`, per-child `reg` plus optional `led-max-microamp`, and `aw2013_chip_enable()/disable()` for regulator gating.
- Integration/risks/study notes: uses two supplies (`vcc`, `vio`) and per-LED blocking brightness/blink ops. Study the power-gating logic carefully: chip enable/disable decisions are based on cached `cdev.brightness` state, so correctness depends on how the LED core updates brightness around callbacks.

## `sources/bpf-next/drivers/leds/leds-bcm6328.c`
- Purpose: Memory-mapped LED controller driver for Broadcom BCM6328, supporting direct on/off LEDs, two shared hardware blink slots, and hardware-controlled link/activity LEDs.
- Important symbols/config: split mode registers `MODE_HI/LO`, shared blink timing fields in `REG_INIT`, `bcm6328_hwled()` for `brcm,hardware-controlled` children, and `bcm6328_blink_set()` slot-allocation logic.
- Integration/risks/study notes: DT-driven platform driver using child `reg` plus optional serial LED config properties. The main study point is resource contention: only two hardware blink intervals exist, so unsupported timings fall back to software blink by returning `-EINVAL`.

## `sources/bpf-next/drivers/leds/leds-bcm6358.c`
- Purpose: Memory-mapped serial LED driver for BCM6358 with simple per-bit on/off control.
- Important symbols/config: `BCM6358_REG_MODE`, `BCM6358_REG_CTRL`, busy polling through `bcm6358_led_busy()`, DT properties `brcm,clk-dat-low` and `brcm,clk-div`, and child `reg` pins up to 32.
- Integration/risks/study notes: platform driver with spinlock-protected register access and default-state restoration from hardware. There is no hardware blink support here; writes block on a polling loop with `udelay()`.

## `sources/bpf-next/drivers/leds/leds-bd2606mvv.c`
- Purpose: I2C/regmap driver for Rohm `BD2606MVV`, exposing up to six LEDs where each adjacent pair shares a brightness register.
- Important symbols/config: `bd2606mvv_brightness_set()` writes pair brightness first, then per-LED power bits in `BD2606_REG_PWRCNT`; child `reg` selects LED number.
- Integration/risks/study notes: if both LEDs in a pair are described, `max_brightness` is forced to `1` to avoid ambiguous shared-brightness control. The probe keeps extra `fwnode_handle_get()` references and never drops them on success, so lifetime accounting deserves scrutiny.

## `sources/bpf-next/drivers/leds/leds-bd2802.c`
- Purpose: Older RGB LED driver for Rohm `BD2802GU`, registering six separate LED class devices plus custom sysfs for raw advanced configuration.
- Important symbols/config: per-RGB state in `struct led_state`, reset GPIO handling, helper families `bd2802_set_on()/set_blink()/turn_off()`, and raw register sysfs files generated by `BD2802_SET_REGISTER(...)`.
- Integration/risks/study notes: no DT/regmap/devm path; this is a hand-managed I2C driver with custom rwsem-protected state and PM restore logic. Advanced configuration mode intentionally bypasses normal state tracking, so debugging needs to account for raw register writes diverging from cached LED state.

## `sources/bpf-next/drivers/leds/leds-blinkm.c`
- Purpose: Driver for BlinkM RGB modules, offering either three separate monochrome LEDs or one multicolor LED plus a device-specific `blinkm/` sysfs group.
- Important symbols/config: `blinkm_transfer_hw()` implements the odd command/read protocol, `blinkm_cmds[]` describes command shapes, and registration is split between `register_separate_colors()` and `register_multicolor()`.
- Integration/risks/study notes: depends on SMBus byte ops, optional multicolor class support, and runtime sysfs control. Visible issues worth studying: LED names are built in a stack buffer then assigned to `cdev.name`, and `blinkm_remove()` unconditionally unregisters three plain LEDs even when the multicolor path was used.

## `sources/bpf-next/drivers/leds/leds-cht-wcove.c`
- Purpose: PMIC LED driver for Intel Cherry Trail Whiskey Cove, exposing charge and indicator LEDs with brightness, blink, and breathing-pattern support.
- Important symbols/config: per-LED register tables in `cht_wc_led_regs[]`, hardware effects via `CHT_WC_LED_EFF_*`, model-specific default charging trigger selection, and full register save/restore across suspend/remove.
- Integration/risks/study notes: uses parent PMIC `regmap` and platform model data from `intel_soc_pmic`. Hardware blink/breathe only supports four coarse frequencies; unsupported periods force software fallback by zeroing delays and returning `-EINVAL`.

## `sources/bpf-next/drivers/leds/leds-clevo-mail.c`
- Purpose: Platform/self-created driver for Clevo laptop “mail” LED, issuing `i8042` controller commands instead of MMIO/I2C writes.
- Important symbols/config: DMI allowlist with optional `nodetect`, command constants for off and two blink rates, `clevo_mail_led_set()` mapping brightness bands to firmware behaviors, and `blink_set()` supporting only default/500ms/1000ms pairs.
- Integration/risks/study notes: tightly coupled to x86 DMI and `i8042_lock_chip()`. It is intentionally narrow: nonstandard blink periods are rejected, and cleanup explicitly forces the LED off by calling the setter directly.

## `sources/bpf-next/drivers/leds/leds-cobalt-qube.c`
- Purpose: Very small platform driver for the single front LED on Cobalt Qube/RaQ hardware.
- Important symbols/config: two hardware bits `LED_FRONT_LEFT`/`RIGHT`, one exported LED `qube::front`, and direct `writeb()` to a mapped register.
- Integration/risks/study notes: no locking or per-instance state; the one logical LED drives both front indicators together. Off writes the bitwise complement of the on-mask, so correctness relies on the hardware’s expected active-low layout.

## `sources/bpf-next/drivers/leds/leds-cobalt-raq.c`
- Purpose: Built-in platform driver for Cobalt RaQ LEDs, exposing separate `web` and `power-off` indicators.
- Important symbols/config: shared global `led_value` protected by `led_value_lock`, LED bits `LED_WEB` and `LED_POWER_OFF`, and a default `power-off` trigger for the second LED.
- Integration/risks/study notes: both LEDs share one MMIO byte, so all updates serialize through the spinlock and cached `led_value`. This is classic non-devm legacy code, but the behavior is straightforward and tightly scoped.
