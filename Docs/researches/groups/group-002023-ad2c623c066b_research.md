## `sources/bpf-next/drivers/input/misc/iqs626a.c`
- Purpose: I2C input driver for Azoteq IQS626A, configuring capacitive/inductive channels plus Hall sensor and optional trackpad/gesture reporting. It can expose two input devices: keypad-like events and a trackpad.
- Important symbols/config: Large register/bitfield map (`IQS626_*`), channel/event descriptors (`iqs626_channels`, `iqs626_events`), packed register mirrors (`struct iqs626_sys_reg`, `struct iqs626_flags`), and per-device state in `struct iqs626_private`. Firmware properties are parsed from child fwnodes with many `azoteq,*` knobs that directly map into register fields.
- Dependencies: Linux I2C, regmap, input, touchscreen helpers, firmware node/property API, threaded IRQs, PM sleep ops. Endianness conversions matter because on-wire structs mix `__be16` and `__le16`.
- Integration role: `probe()` verifies product ID, snapshots default config from hardware, overlays DT/firmware properties via `iqs626_parse_prop()`, initializes input devices, requests IRQ, waits for ATI completion, then registers keypad. Runtime path is `iqs626_irq()` -> `iqs626_report()`, which also restores configuration after watchdog-triggered device reset.
- Risks: Configuration logic is dense and register-layout-specific; many fields are shared/overloaded between channel types, so DT mistakes can silently alter unrelated behavior. Event-mask semantics are inverted in places (mask bit cleared means enabled), which is easy to misread during maintenance. Trackpad mode splits into raw-coordinate vs gesture-key mode based on gesture mapping presence.
- Study notes: The main mental model is “read default register image, mutate per DT, write back whole config blob.” Channel parsing fans out through `iqs626_parse_channel()` into ATI/event/pin/trackpad helpers; suspend/resume manually force power modes around auto-mode switching.

## `sources/bpf-next/drivers/input/misc/iqs7222.c`
- Purpose: More generic Azoteq IQS7222A/B/C/D capacitive input driver supporting multiple firmware/product variants, with channels, sliders, trackpads, GPIO-linked events, and gesture/key/ABS reporting.
- Important symbols/config: Variant table `iqs7222_devs[]` describes product IDs, minimum firmware, register-group geometry, protocol quirks, and gesture timing formats. `iqs7222_props[]` is a declarative property-to-register-field map used by `iqs7222_parse_props()`. Event descriptors (`iqs7222_kp_events`, `iqs7222_sl_events`, `iqs7222_tp_events`) drive DT parsing and runtime decoding.
- Dependencies: Raw I2C transactions instead of regmap, GPIO descriptors for RDY/reset, input/touchscreen, fwnode property API, ktime-based polling/timeouts. Uses explicit little-endian conversions and variable-width address phases.
- Integration role: `probe()` resets hardware, identifies the exact supported variant, bulk-reads current register groups into setup arrays, applies DT overrides, bulk-writes groups back, triggers ATI, reports initial state, then registers one input device handling keys/sliders/trackpad. IRQs are edge/level from the RDY GPIO and also gate unsolicited communication.
- Risks: The protocol layer is subtle: device only communicates inside RDY windows, force-communication writes can race RDY transitions, and retries are mandatory. Variant support depends on exact product/fw thresholds; unsupported but similar revisions are rejected. Setup arrays are indexed by variant-specific row/column counts, so any mismatch between descriptors and parsing logic would corrupt register programming.
- Study notes: Read this file in three layers: transport (`force_comms`, burst read/write), variant description (`iqs7222_devs`/register groups), then DT parsing/reporting. `iqs7222_dev_init()` is central: it bulk syncs setup arrays with hardware and re-triggers ATI after writes.

## `sources/bpf-next/drivers/input/misc/keyspan_remote.c`
- Purpose: USB input driver for the Keyspan DMR remote, decoding a custom bitstream carried in 8-byte interrupt packets into button press/release events.
- Important symbols/config: Vendor/product IDs for UIA11, bit-pattern constants (`ZERO`, `ONE`, `SYNC`, `STOP`), static `keyspan_key_table[]`, parser state in `struct bit_tester`, and staged decode state (`remote->stage` 0/1/2). `keyspan_check_data()` implements the parser.
- Dependencies: USB core/input glue (`usb/input.h`), coherent URB buffer handling, interrupt IN endpoint discovery, input key reporting with MSC scan codes.
- Integration role: `probe()` allocates USB/input objects, sends three vendor control messages in `keyspan_setup()`, builds the keymap and URB, and registers the input device. Runtime is interrupt-driven: `keyspan_irq_recv()` resubmits the URB continuously and feeds data into the staged bitstream decoder.
- Risks: Parser robustness depends on packet ordering and repeated-message behavior; several `keyspan_load_tester()` calls in stage 2 ignore error returns, so malformed/incomplete streams may continue with stale state. The toggle bit is used to suppress repeats, meaning lost packets can collapse state transitions rather than explicitly reporting errors.
- Study notes: The core logic is not USB-specific; it is essentially a finite-state decoder over pulse-coded bits. Understand stage 0/1/2 first, then the rest of the driver is straightforward USB input plumbing.

## `sources/bpf-next/drivers/input/misc/kxtj9.c`
- Purpose: I2C accelerometer driver for Kionix KXTJ9, supporting either IRQ-driven data-ready mode or polled input mode.
- Important symbols/config: Register constants (`CTRL_REG1`, `DATA_CTRL`, `INT_CTRL1`), ODR lookup table `kxtj9_odr_table[]`, platform data contract `struct kxtj9_platform_data`, and device state in `struct kxtj9_data` including cached control bytes and axis mapping/negation.
- Dependencies: SMBus byte ops plus raw I2C transfers, input core with optional polling, platform data from board code (`include/linux/input/kxtj9.h`), PM sleep ops, IRQ threading.
- Integration role: `probe()` validates bus capabilities and platform data, runs optional board init hooks, verifies `WHO_AM_I`, sets up the input device, chooses polling or IRQ mode based on `client->irq`, and exposes a `poll` sysfs attribute only in IRQ mode. Open/close power the device on/off around active use.
- Risks: The driver still relies entirely on platform data, not firmware properties. `kxtj9_report_acceleration_data()` continues processing after a read error, so stale/undefined `acc_data` could be reported. `kxtj9_set_poll()` ignores the return value of `kxtj9_update_odr()`, so sysfs writes may appear successful even if hardware programming fails.
- Study notes: Key design split is “IRQ mode reports on hardware DRDY; polling mode uses input polling and adjusts ODR dynamically.” Power sequencing is simple: clear PC1 before reprogramming, then restore it.

## `sources/bpf-next/drivers/input/misc/m68kspkr.c`
- Purpose: Minimal m68k platform beeper driver exposing `EV_SND` (`SND_BELL`, `SND_TONE`) through the input subsystem.
- Important symbols/config: Single event callback `m68kspkr_event()`, global platform device registration in module init, and use of architecture hook `mach_beep`.
- Dependencies: m68k machine-dependent `mach_beep`, platform device/driver core, input core.
- Integration role: Module init checks `mach_beep` availability, registers a synthetic platform device plus driver, and the probe allocates/registers an input device. Remove/shutdown force the speaker off.
- Risks: Return values use raw `-1` instead of standard `-EINVAL`. Functionality is entirely contingent on low-level arch support; without `mach_beep` the module is inert.
- Study notes: This is a classic tiny beeper driver. The only real hardware behavior is frequency-to-counter conversion and the `mach_beep(count, -1)` call.

## `sources/bpf-next/drivers/input/misc/max7360-rotary.c`
- Purpose: Rotary encoder input driver for the MAX7360 MFD, using the parent regmap and parent interrupt to report relative or absolute rotation.
- Important symbols/config: `struct max7360_rotary` holds axis mode, step count, rollover, debounce, and current absolute position. `max7360_rotary_hw_init()` programs `MAX7360_REG_RTRCFG`; `max7360_rotary_report_event()` converts signed counter deltas into REL or ABS events.
- Dependencies: Parent MAX7360 regmap/MFD definitions, platform device, fwnode properties on the parent, input core, PM wake IRQ helpers.
- Integration role: `probe()` pulls the parent regmap and parent-named IRQ `"inti"`, reads rotary properties from the parent node, registers an input device, initializes hardware, and enables wakeup support. IRQ handler reads `MAX7360_REG_RTR_CNT` and reports signed 8-bit deltas.
- Risks: Absolute mode uses `steps` as the modulus/max and initializes ABS range to `0..steps`, but clamping logic uses `maxval - 1`; that asymmetry is worth watching when interpreting user-visible range. Properties are read from `dev->parent`, not the child platform device, which is important for DT layout.
- Study notes: Small driver; the main distinction is REL vs ABS semantics. Hardware counter appears to deliver accumulated signed deltas, not single-step events.

## `sources/bpf-next/drivers/input/misc/max77650-onkey.c`
- Purpose: ONKEY input driver for MAX77650/77651 PMICs, reporting either a push button (`EV_KEY`) or slide switch (`EV_SW`) based on configuration.
- Important symbols/config: `MAX77650_ONKEY_MODE_*`, simple `struct max77650_onkey`, separate rising/falling IRQ handlers, and optional `linux,code` plus `maxim,onkey-slide` properties.
- Dependencies: Parent PMIC regmap, platform IRQs named `"nEN_F"` and `"nEN_R"`, input core.
- Integration role: `probe()` gets the parent regmap, configures the global ONKEY mode bit, fetches edge IRQs, allocates the input device, requests the two IRQs, and registers input capability. Runtime simply maps falling to release and rising to press.
- Risks: Behavior depends on external IRQ polarity/naming being correct in the parent MFD. There is no suspend/wakeup logic in this leaf driver.
- Study notes: Very thin wrapper over PMIC interrupts. The only real device programming is selecting push vs slide mode.

## `sources/bpf-next/drivers/input/misc/max77693-haptic.c`
- Purpose: Force-feedback haptic driver for MAX77693/MAX77705/MAX77843, driving either external PWM-controlled vibration or internal paths with regulator and PMIC register programming.
- Important symbols/config: Variant enum `enum max77693_types`, state in `struct max77693_haptic`, device-specific config write path `max77693_haptic_configure()`, optional MAX77843 bias control, and memless FF callback `max77693_haptic_play_effect()`.
- Dependencies: PMIC regmaps from parent MFD, PWM framework, regulator framework, input FF memless API, workqueues, PM sleep ops.
- Integration role: `probe()` selects the correct regmap/register layout per PMIC variant, acquires PWM/regulator, creates an FF-capable input device, and registers it. Open enables bias/regulator; rumble requests schedule work that updates PWM duty and PMIC enable bits; suspend/resume mirror the enabled state.
- Risks: Enable/disable sequencing spans PWM, PMIC config, low-system settings, and optional bias; failures in the middle rely on partial rollback. Duty-cycle math uses `state.period + pwm_duty` divided by 2, so the configured PWM duty is centered around 50%, which is specific to this hardware’s expected waveform.
- Study notes: Treat this as a state machine around `enabled`, `magnitude`, and `pwm_duty`. Variant differences are mostly register addresses/bit layouts, not behavioral redesign.

## `sources/bpf-next/drivers/input/misc/max8925_onkey.c`
- Purpose: Power-key driver for the MAX8925 PMIC, turning PMIC press/release IRQs into `KEY_POWER` events and re-enabling hard reset handling.
- Important symbols/config: Status bit `SW_INPUT`, hard-reset bit `HARDRESET_EN`, per-device `struct max8925_onkey_info`, and a single threaded IRQ handler for both press and release.
- Dependencies: MAX8925 MFD helper APIs (`max8925_reg_read`, `max8925_set_bits`), platform IRQs, input core, PM sleep ops interacting with parent `wakeup_flag`.
- Integration role: `probe()` grabs two IRQs from the platform device, allocates/registers an input device, and requests both IRQs with the same threaded handler. The handler reads `MAX8925_ON_OFF_STATUS`, reports `KEY_POWER`, and re-enables hardware hard reset.
- Risks: Suspend/resume manipulate parent `chip->wakeup_flag` using `1 << irq_number`; that assumes IRQ numbers fit that bitmap scheme. No explicit status read is checked for failure in the IRQ handler before reporting.
- Study notes: This is another thin PMIC button leaf. The extra wrinkle is the post-event write rearming hard reset.

## `sources/bpf-next/drivers/input/misc/max8997_haptic.c`
- Purpose: Haptic/rumble driver for MAX8997 using either internal pattern generation or external PWM mode, exposed through the FF memless input API.
- Important symbols/config: `struct max8997_haptic`, internal pattern register programming in `max8997_haptic_configure()`, regulator/PWM resource handling, and rumble strength mapped to a percentage-like `level`.
- Dependencies: MAX8997 MFD private/public headers, direct register write helpers (`max8997_write_reg`), PWM, regulator, workqueues, memless FF input framework, platform data (`max8997_haptic_platform_data`).
- Integration role: `probe()` consumes platform data from the parent MFD, chooses internal vs external mode, acquires regulator/PWM as needed, sets up FF input, and registers the device. Effects schedule work; close/removal disable haptics and free resources.
- Risks: Strong dependence on legacy platform data and synchronous register writes with ignored return values inside configuration helpers. External-mode PWM is started only after regulator/config writes due to historical ordering assumptions. Removal uses manual resource management rather than devm, so error paths matter.
- Study notes: The driver is split by mode: internal mode programs predefined pattern banks; external mode treats rumble level as PWM duty. The workqueue is the serialization point for effect changes.

## `sources/bpf-next/drivers/input/misc/mc13783-pwrbutton.c`
- Purpose: Multi-button power/on-key driver for MC13783, supporting up to three ONOFD inputs with configurable polarity, debounce, reset enable, and per-button keycodes.
- Important symbols/config: `struct mc13783_pwrb`, interrupt sense bits `MC13783_IRQSENSE1_ONOFD*`, PMIC power-control register fields for debounce/reset, and platform data `mc13xxx_buttons_platform_data`.
- Dependencies: MC13xxx core APIs (`mc13xxx_reg_read`, `mc13xxx_irq_request`, locking helpers), platform data, input core, platform driver.
- Integration role: `probe()` reads board-specific platform data, allocates the input device plus private state, configures debounce/reset bits in `MC13783_REG_POWER_CONTROL_2`, requests enabled button IRQs, and registers the input device keyed by `priv->keymap`. The IRQ handler reads the sense register and reports the matching key with optional polarity inversion.
- Risks: Entirely platform-data-driven; no DT path is visible. Error unwinding is manual and coupled to MC13xxx locking. Multiple buttons share one input device and a small keymap array, so consumers must rely on reported keycodes rather than button indices.
- Study notes: Understand this as a board-configurable wrapper over three PMIC interrupt sources. The probe logic primarily maps pdata flags to IRQ registration and PMIC debounce/reset bits.

## `sources/bpf-next/drivers/input/misc/mma8450.c`
- Purpose: Simple polled I2C accelerometer driver for the Freescale MMA8450.
- Important symbols/config: Register helpers (`mma8450_read`, `mma8450_write`, `mma8450_read_block`), polling callback `mma8450_poll()`, and power-up/down via `mma8450_open()`/`mma8450_close()`. Fixed poll defaults are 100 ms with max 500 ms.
- Dependencies: SMBus byte and block transactions, input polling API, OF/I2C device matching.
- Integration role: `probe()` checks adapter capabilities, verifies `WHO_AM_I`, allocates a polled input device with ABS XYZ ranges, sets polling intervals, and registers it. On open it configures the sensor active; on close it puts the device back into standby/reset-ish state.
- Risks: Very minimal configuration support; no DT properties beyond compatible are used. `mma8450_open()` hardcodes control register values instead of building them from named fields, so extension requires datasheet cross-reference.
- Study notes: This is a clean baseline accelerometer driver. The data path reads 6 bytes and reconstructs signed 12-bit samples from interleaved LSB/MSB pairs.

## `sources/bpf-next/drivers/input/misc/nxp-bbnsm-pwrkey.c`
- Purpose: Power-key driver for NXP BBNSM block, using a syscon regmap plus an IRQ and timer-based release polling to expose `KEY_POWER`-style events.
- Important symbols/config: BBNSM register offsets and event bits, timer-driven `bbnsm_pwrkey_check_for_events()`, suspended-state flag, and wake integration through `pm_wakeup_event`/`dev_pm_set_wake_irq`.
- Dependencies: Syscon regmap from parent DT node, timer API, input core, platform IRQs, wake IRQ helpers.
- Integration role: `probe()` obtains the parent syscon regmap, configures BBNSM control/event registers, sets up the debounce/repeat timer, requests the IRQ, registers the input device, and enables wakeup. IRQ only handles the press-side event and schedules timer polling to detect release/long-press persistence.
- Risks: Driver relies on repeated polling after press because hardware seems not to generate a direct release IRQ. Several regmap reads/writes ignore return values, which can mask hardware access failures. Shared IRQ usage plus write-to-clear event handling makes interrupt-source interactions important.
- Study notes: The important model is “IRQ detects BTN_OFF edge, timer confirms stable pressed/released state.” Suspend path only toggles a boolean used to synthesize a missed press right after resume.

## `sources/bpf-next/drivers/input/misc/palmas-pwrbutton.c`
- Purpose: Power-button driver for TI Palmas PMICs, reporting `KEY_POWER` and optionally configuring long-press shutdown duration and debounce from DT.
- Important symbols/config: `struct palmas_pwron`, delayed work `input_work` used to poll for release, `struct palmas_pwron_config`, and DT parsing in `palmas_pwron_params_ofinit()`.
- Dependencies: Palmas MFD accessors (`palmas_read`, `palmas_update_bits`), input core, threaded IRQ, delayed work, OF properties.
- Integration role: `probe()` parses optional DT timings, allocates state/input device, programs `PALMAS_LONG_PRESS_KEY` fields, requests the IRQ, registers the input device, and marks it wake-capable. IRQ reports press immediately and schedules delayed work that repeatedly reads line state until release.
- Risks: Manual allocation/free path, not devm-managed. Release detection depends on polling `PALMAS_INT1_LINE_STATE`, so unusual interrupt timing or line-state behavior could delay release reporting. DT timing values are rounded up to the nearest supported discrete setting.
- Study notes: Similar structure to the BBNSM driver: hardware gives a press interrupt, software polls until release. Long-press configuration is independent of Linux key reporting.

## `sources/bpf-next/drivers/input/misc/pcap_keys.c`
- Purpose: Very small input driver for Motorola PCAP2 power-key and headphone-button events.
- Important symbols/config: `struct pcap_keys`, shared IRQ handler `pcap_keys_handler()`, and use of `PCAP_REG_PSTAT` plus interrupt-to-PCAP mapping helpers.
- Dependencies: EZX PCAP MFD APIs (`ezx_pcap_read`, `pcap_to_irq`, `irq_to_pcap`), platform driver, input core.
- Integration role: `probe()` allocates state and input device, exposes `KEY_POWER` and `KEY_HP`, registers the input device, and requests two IRQs. IRQ handler reads status, maps ONOFF or MIC sources to active-low key states, and syncs.
- Risks: Uses manual resource management and old-style request/free IRQ flow. No debounce or wake management is implemented here.
- Study notes: Essentially a two-key interrupt bridge from the PCAP PMIC into the input subsystem.

## `sources/bpf-next/drivers/input/misc/pcf8574_keypad.c`
- Purpose: I2C keypad driver for up to 16 keys connected through a PCF8574 I/O expander, decoding matrix position from two nibble reads.
- Important symbols/config: Static keycode table `pcf8574_kp_btncode[]`, `struct kp_data`, `read_state()` which writes row masks and reads back column data, and simple threaded IRQ handler comparing `laststate` to current state.
- Dependencies: SMBus byte ops, threaded IRQ, input core, I2C driver core.
- Integration role: `probe()` verifies the expander responds, allocates state/input device, populates the keymap, snapshots initial state, requests a low-level threaded IRQ, and registers the input device. IRQ handler reports press/release transitions based on changed decoded state.
- Risks: `read_state()` assumes exactly one active row and column and derives the key index by counting shifts; ambiguous/multiple-key presses are not handled. Return values from SMBus reads/writes are not checked in `read_state()`, so bus errors can look like bogus key indices.
- Study notes: The key decoding is compact but device-specific: one write/read for rows, one for columns, then map the intersection to 1..16.

## `sources/bpf-next/drivers/input/misc/pcspkr.c`
- Purpose: Standard PC speaker beeper driver exposing `EV_SND` through PIT channel 2 programming.
- Important symbols/config: `pcspkr_event()` handles `SND_BELL`/`SND_TONE`, uses `PIT_TICK_RATE`, I/O ports `0x43/0x42/0x61`, and the global `i8253_lock`.
- Dependencies: x86 PIT/i8253 support, raw I/O port access, input core, platform driver.
- Integration role: `probe()` allocates/registers a synthetic input device; event callback directly manipulates the PIT and speaker gate bits; remove/suspend/shutdown always silence the speaker.
- Risks: Hardware-specific and nonportable by design. No validation beyond sound-event type/code.
- Study notes: This is the reference “speaker as input sound device” implementation. The event path is synchronous and entirely register-level.

## `sources/bpf-next/drivers/input/misc/pf1550-onkey.c`
- Purpose: PF1550 PMIC ONKEY driver, mapping several ONKEY duration interrupts into a single `KEY_POWER` input stream and handling suspend wake behavior.
- Important symbols/config: `PF1550_ONKEY_IRQ_NR` fixed at 6, `struct onkey_drv_data`, IRQ classification in `pf1550_onkey_irq_handler()`, optional `nxp,disable-key-power` property that clears hardware reset behavior.
- Dependencies: Parent PF1550 regmap/data, platform IRQ enumeration, input core, PM sleep ops.
- Integration role: `probe()` obtains parent PF1550 context, optionally disables PMIC power-off/reset behavior, allocates the input device, requests all six ONKEY-related IRQs, and registers the device. Suspend either masks interrupts in PMIC registers or enables IRQ wake depending on wakeup capability.
- Risks: IRQ handler determines the interrupt type by repeatedly calling `platform_get_irq()` and comparing numbers on every interrupt; functional but inefficient and tightly coupled to platform IRQ ordering. All long-duration IRQs are collapsed to “pressed” and only `PUSHI` maps to release.
- Study notes: The PMIC appears to emit separate IRQs for different hold lengths; Linux reduces them to one logical power key. The `disable-key-power` path changes platform power behavior, not just input semantics.

## `sources/bpf-next/drivers/input/misc/pm8941-pwrkey.c`
- Purpose: Qualcomm PMIC power-key/resin driver family, supporting multiple PON generations, optional debounce/pull-up programming, reboot-time PS_HOLD reset-type configuration, and software debounce.
- Important symbols/config: Variant descriptor `struct pm8941_data`, runtime state `struct pm8941_pwrkey`, reboot notifier `pm8941_reboot_notify()`, software debounce init from `PON_DBC_CTL`, and OF match table binding compatible strings to variant data.
- Dependencies: Parent regmap, platform/OF address discovery, reboot notifier, input core, PM sleep ops.
- Integration role: `probe()` locates the correct regmap/base address, reads PMIC revision/subtype, optionally programs hardware debounce and pull-up, computes a software debounce window from hardware settings, requests the IRQ, registers input, and optionally registers a reboot notifier to choose shutdown/warm/hard reset PS_HOLD behavior.
- Risks: This driver mixes several generations with subtly different register semantics; `subtype`, `revision`, and optional `pon_pbs_baseaddr` all matter. IRQ handler simulates a press if it sees a release without prior press, which is pragmatic but hides ordering issues from callers.
- Study notes: Read this as a generic framework parameterized by `pm8941_data`. The interesting part is the interaction between hardware debounce, inferred software debounce, and reboot-time PON reset configuration.

## `sources/bpf-next/drivers/input/misc/pm8xxx-vibrator.c`
- Purpose: FF memless vibrator driver for several Qualcomm PMICs (PM8058/PM8921/PM8916/PMI632), mapping rumble magnitude to PMIC drive voltage configuration.
- Important symbols/config: Per-variant register layout in `struct pm8xxx_regs`, dynamic level macros `VIB_*`, runtime state `struct pm8xxx_vib`, and worker `pm8xxx_work_handler()` that converts FF speed to an mV-equivalent level and programs the PMIC.
- Dependencies: Parent regmap, OF match data for register layout, input FF memless API, workqueues, PM sleep ops.
- Integration role: `probe()` reads the base register offset from the child `reg` property, combines it with variant-specific offsets, switches the vibrator into manual mode, creates the FF input device, and registers it. Effects only update `speed`; the worker computes the real level and writes enable/drive registers.
- Risks: Voltage scaling differs across PMIC families and is encoded through macros that depend on whether a second drive register exists. Suspend force-disables hardware without updating `active`, so post-resume state restoration is not attempted. Manual-mode preparation assumes preserving only certain bits in the drive register.
- Study notes: The driver’s essence is “FF strength byte -> scaled millivolt drive -> bitfield writes.” Variant abstraction is clean and worth reusing as a pattern for closely related PMIC blocks.
