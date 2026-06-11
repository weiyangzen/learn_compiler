## `sources/bpf-next/drivers/input/keyboard/applespi.c`
- Purpose: SPI transport/input driver for newer MacBook keyboard + touchpad hardware, including ACPI interface switching, keyboard event decoding, multitouch reporting, Caps Lock LED control, and keyboard backlight persistence.
- Important symbols/config: wire formats in `struct message`, `struct spi_packet`, `struct keyboard_protocol`, `struct touchpad_protocol`; driver state in `struct applespi_data`; module params `fnmode`, `fnremap`, `iso_layout`, `touchpad_dimensions`; command queueing via `want_*` flags and `cmd_msg_lock`; ACPI methods `SIEN`/`SIST` and `_GPE`; EFI variable storage for backlight level.
- Dependencies/integration: built on SPI async transfers, ACPI GPE notifications, Linux input/MT/LED frameworks, debugfs, CRC16 helpers, EFI runtime services, and local tracepoints from `applespi_trace.h`; probe registers keyboard immediately, touchpad later via a work item after model-info response.
- Risks: protocol handling is stateful and timing-sensitive; write/read exchanges are serialized and time out after 1s; message reassembly is hard-limited to `MAX_PKTS_PER_MSG == 2`; resume relies on ACPI re-enable plus touchpad re-init; corrupted CRC/path errors clear active flags to avoid deadlock, so failures can silently drop in-flight state.
- Study notes: keyboard translation is layered (`scancode -> fn remap -> ISO swap`); touchpad coordinates are model-table driven with optional module override; debugfs can record observed touchpad extents; `smp_store_release`/`smp_load_acquire` protect async publication of the touchpad input device.

## `sources/bpf-next/drivers/input/keyboard/applespi.h`
- Purpose: shared local header for applespi event taxonomy used by the driver and tracepoints.
- Important symbols/config: `enum applespi_evt_type` distinguishes init/backlight/caps-lock commands and read-side IRQ/data/CRC events; `enum applespi_pkt_type` labels read/write/status packet directions.
- Dependencies/integration: consumed by `applespi.c` and `applespi_trace.h`; values are used for trace routing, not hardware protocol encoding.
- Risks: event bits are sparse and semantic-only; adding new event types requires coordinated trace/driver updates.
- Study notes: the enum is deliberately bit-based, which makes it easy to filter or extend trace categories later.

## `sources/bpf-next/drivers/input/keyboard/applespi_trace.h`
- Purpose: defines applespi tracepoints for packet/message dumps and IRQ observation.
- Important symbols/config: `DECLARE_EVENT_CLASS(dump_message_template)` captures event type, packet type, and raw buffer bytes; `DEFINE_DUMP_MESSAGE_EVENT(...)` instantiates command/data/CRC tracepoints; `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` wire the generated trace source.
- Dependencies/integration: depends on Linux tracepoint infrastructure and `applespi.h`; `CREATE_TRACE_POINTS` in `applespi.c` materializes the trace definitions.
- Risks: trace payloads copy raw packet buffers, so enabling tracing on busy hardware can be high-volume; consumers must interpret buffers using the protocol structs in `applespi.c`.
- Study notes: this file is purely instrumentation; runtime behavior is unchanged unless tracepoints are enabled.

## `sources/bpf-next/drivers/input/keyboard/atakbd.c`
- Purpose: minimal Atari keyboard frontend that translates Atari scancodes into Linux input events; low-level ACIA handling lives elsewhere in arch code.
- Important symbols/config: static `atakbd_keycode[]` table, global `atakbd_dev`, interrupt callback `atakbd_interrupt()`, and arch hook `atari_input_keyboard_interrupt_hook`.
- Dependencies/integration: depends on m68k Atari platform helpers (`atari_keyb_init()`, hardware presence macros, interrupt hook variables) plus the input core.
- Risks: only handles keyboard scancodes `< 0x73`; higher values are logged as likely mouse data; there is no filtering for unmapped zero keycodes before `input_report_key()`.
- Study notes: probe is entirely platform-gated (`MACH_IS_ATARI`, `ST_MFP`); this driver is intentionally thin because interrupt multiplexing is handled in `arch/m68k/atari/atakeyb.c`.

## `sources/bpf-next/drivers/input/keyboard/atkbd.c`
- Purpose: full AT/PS/2 keyboard driver for serio ports, supporting translated/raw scan sets, LEDs, repeat rate control, reconnect/resume, firmware keymaps, Vivaldi top-row metadata, and long-standing platform quirks.
- Important symbols/config: central state in `struct atkbd`; default keymaps `atkbd_set2_keycode[]`, `atkbd_set3_keycode[]`, `atkbd_unxlate_table[]`; PS/2 command constants; module params `set`, `reset`, `softrepeat`, `softraw`, `scroll`, `extra`, `terminal`; sysfs attrs for runtime toggles and `force_release`.
- Dependencies/integration: built on serio + libps2, input core, delayed work, DMI/property APIs, and optional firmware properties (`linux,keymap`, `function-row-physmap`); registers as a `serio_driver`.
- Risks: scan translation state machine (`emul`, `release`, `xl_bit`) is subtle; runtime sysfs changes swap input devices live; many DMI quirks and “forced release” paths exist because hardware behavior is inconsistent; translated controllers can hide true device behavior and suppress certain keyboard types.
- Study notes: key processing separates protocol parsing from keymap lookup; reconnect fully reprobes the keyboard and reapplies LEDs/repeat; `scroll` repurposes special scancodes into wheel events; Vivaldi metadata is exposed only when firmware provides it.

## `sources/bpf-next/drivers/input/keyboard/bcm-keypad.c`
- Purpose: Broadcom matrix keypad controller driver using MMIO registers plus threaded IRQ reporting.
- Important symbols/config: register offsets/bitfields (`KPCR`, `KPIOR`, `KPEMR`, `KPSSR`, `KPIMR`, `KPICR`); runtime state in `struct bcm_kp`; DT-derived dimensions, debounce filter settings, row/column output choice, pull-up mode, and optional clock rate.
- Dependencies/integration: depends on OF properties, matrix-keypad helpers for keymap construction, common clock API, threaded IRQs, and platform MMIO resources.
- Risks: hardware state depends heavily on DT correctness; `bcm_kp_start()` appears to assign `last_state[0]` twice and never initialize `last_state[1]`, which is worth validating; pull-up mode inverts sensed meaning, so polarity bugs would misreport presses.
- Study notes: IMR values are synthesized from row/column count; edge mode is hardcoded to both edges for every slot; device is powered/configured on input open and stopped on close.

## `sources/bpf-next/drivers/input/keyboard/cap11xx.c`
- Purpose: I2C/regmap driver for Microchip CAP11xx capacitive touch sensors, exposing touch channels as keys and optionally exposing device LEDs.
- Important symbols/config: `struct cap11xx_priv`, per-model capability table `struct cap11xx_hw_model`, regmap defaults/volatile policy, DT properties for gain, IRQ polarity, delta sensitivity, thresholds, calibration sensitivity, signal guard, and `linux,keycodes`.
- Dependencies/integration: uses I2C, regmap, input core, OF parsing, optional LED class registration, and threaded IRQ handling; model selection comes from OF/I2C match data.
- Risks: behavior varies materially by model flags (`has_gain`, `has_signal_guard`, etc.); deep sleep is intentionally skipped when LEDs are present; there is a visibly broken unused macro `CAP11XX_REG_SENSOR_CALIB` referencing undefined `X`; probe logs the model twice.
- Study notes: interrupt handling must first clear/deassert the main-control interrupt bit before reading status; per-channel calibration sensitivities are packed 2 bits each into two registers; default keycodes are sequential `KEY_A + i`.

## `sources/bpf-next/drivers/input/keyboard/charlieplex_keypad.c`
- Purpose: polled GPIO charlieplex keypad driver that drives one line high at a time and reads the others to detect a single closed switch.
- Important symbols/config: `struct charlieplex_keypad`; debounce fields `debounce_threshold`, `debounce_count`, `debounce_code`, `current_code`; configurable `poll-interval`, `debounce-delay-ms`, `settling-time-us`.
- Dependencies/integration: uses GPIO descriptor arrays, matrix-keypad keymap helpers, polled input infrastructure, and firmware properties.
- Risks: visible code treats scan code `0` specially/incorrectly in `charlieplex_keypad_report_key()` (`> 0` / truthy checks), so the `(row0,col0)` key cannot be reported/released correctly; scan loop returns after the first detected key, so simultaneous presses are not represented.
- Study notes: line names are generated dynamically for GPIO consumer labeling; debounce is based on repeated identical poll results rather than IRQ timestamps.

## `sources/bpf-next/drivers/input/keyboard/clps711x-keypad.c`
- Purpose: polled keypad driver for CLPS711X using a syscon register to drive columns and GPIO rows for sensing.
- Important symbols/config: `struct clps711x_keypad_data`, per-row `last_state` bitmaps, fixed `CLPS711X_KEYPAD_COL_COUNT == 8`, `poll-interval` property, and `SYSCON1_KBDSCAN` programming.
- Dependencies/integration: depends on syscon/regmap, GPIO descriptors, matrix-keypad helpers, and the input polling API.
- Risks: row input reads are retried until two consecutive samples match, which helps noise but can increase latency; only 8 columns are supported by design; scan/reset logic assumes exclusive ownership of the KBDSCAN syscon bits.
- Study notes: the driver emits `MSC_SCAN` on press transitions; columns are explicitly driven low after each scan step and before polling starts.

## `sources/bpf-next/drivers/input/keyboard/cros_ec_keyb.c`
- Purpose: ChromeOS EC keyboard driver that receives matrix/button/switch events from the EC event protocol and converts them into Linux input events, with optional ghost filtering and Fn-layer remapping.
- Important symbols/config: `struct cros_ec_keyb`; non-matrix map `cros_ec_keyb_bs[]`; doubled-row keymap scheme for Fn mappings; notifier callback `cros_ec_keyb_work()`; firmware properties for matrix size, `google,needs-ghost-filter`, and `function-row-physmap`.
- Dependencies/integration: tightly coupled to `cros_ec_device`, EC host commands (`EC_CMD_MKBP_INFO`), matrix-keypad helpers, notifier chains, sysrq handling, and Vivaldi function-row support.
- Risks: ghost handling is coarse and drops the whole state snapshot when ghosting is detected; Fn-map behavior depends on a specially shaped keymap with extra rows; suspend-time events are discarded unless wake is enabled; supported switch/button presence is queried dynamically from the EC.
- Study notes: matrix and non-matrix inputs are split into separate `input_dev`s; resume explicitly re-queries switch state because switches are level-like and easy to miss during suspend; `setkeycode` recomputes whether the Fn layer is active.

## `sources/bpf-next/drivers/input/keyboard/cypress-sf.c`
- Purpose: I2C touchkey driver for Cypress StreetFighter hardware, exposing a small bitmask of capacitive buttons as Linux keys.
- Important symbols/config: `struct cypress_sf_data`; status register `CYPRESS_SF_REG_BUTTON_STATUS`; supplies `vdd`/`avdd`; optional `linux,keycodes` property with fallback to Back/Menu.
- Dependencies/integration: uses SMBus byte reads, bulk regulator APIs, threaded IRQs, PM suspend/resume hooks, and input core registration.
- Risks: status width is effectively limited to one byte, so key count beyond 8 would not make sense; resume does not refresh current key state before reenabling IRQs; probe defaults to two keys if the property length query fails.
- Study notes: change detection is bitmap-based against cached `keystates`; regulators are lifecycle-managed with a devm action so normal teardown always powers the device down.

## `sources/bpf-next/drivers/input/keyboard/dlink-dir685-touchkeys.c`
- Purpose: one-off I2C touchkey driver for the DIR-685 router front panel.
- Important symbols/config: `struct dir685_touchkeys`; fixed 6-byte input packet with pressed bits taken from the final big-endian 16-bit field; hardcoded 7-key code table; one-time backlight-max command `{ 0xa7, 0x40 }`.
- Dependencies/integration: depends on raw I2C transfer APIs, threaded IRQs, and the input subsystem.
- Risks: protocol parsing is fixed and device-specific, with little validation beyond read length; one key is intentionally `KEY_RESERVED` because the author could not activate it; brightness setup failure is only warned, not fatal.
- Study notes: the driver keeps a cached `cur_key` bitmask and reports only transitions; the exposed keys are directional navigation, Enter, and WPS.

## `sources/bpf-next/drivers/input/keyboard/ep93xx_keypad.c`
- Purpose: platform driver for the EP93xx matrix keypad controller using MMIO registers and a single IRQ-driven capture register.
- Important symbols/config: register layout `KEY_INIT`, `KEY_DIAG`, `KEY_REG`; debounce/prescale fields; state in `struct ep93xx_keypad`; fixed 8x8 matrix keymap.
- Dependencies/integration: uses matrix-keypad helpers, platform clock/MMIO APIs, wake IRQ plumbing, and simple PM ops.
- Risks: event model is limited by hardware to `0/1/2 keys` states from `KEY_REG`; more complex rollover/ghost handling is absent; suspend/resume manipulate the clock directly under the input mutex and assume register programming can simply be restored.
- Study notes: device is only configured/enabled on input open; the IRQ handler tracks previously pressed `key1`/`key2` to generate releases when the hardware changes from 2-key to 1-key or no-key states.

## `sources/bpf-next/drivers/input/keyboard/goldfish_events.c`
- Purpose: generic Android Goldfish emulator event device driver that imports event capabilities and ABS parameters from MMIO “pages” and then forwards interrupt-fed triplets `(type, code, value)` to input core.
- Important symbols/config: page IDs `PAGE_NAME`, `PAGE_EVBITS`, `PAGE_ABSDATA`; `struct event_dev`; helpers `events_import_bits()` and `events_import_abs_params()`.
- Dependencies/integration: platform MMIO + IRQ resources, optional OF/ACPI match tables, and standard input registration.
- Risks: capability import trusts the device-exposed lengths and bitmap content; MMIO area is hardcoded to 4096 bytes; every IRQ is assumed to provide exactly one complete input event triple.
- Study notes: this is intentionally generic and device-driven; the keymap/device name comes from the emulated hardware, not a kernel-side table.

## `sources/bpf-next/drivers/input/keyboard/gpio_keys.c`
- Purpose: general GPIO/IRQ keyboard-switch driver with debounce, wakeup, optional IRQ-only buttons, sysfs enable/disable controls, and support for key/switch/abs events.
- Important symbols/config: per-button state in `struct gpio_button_data`; driver container `struct gpio_keys_drvdata`; DT translation via `gpio_keys_get_devtree_pdata()`; sysfs attrs `keys`, `switches`, `disabled_keys`, `disabled_switches`; wake handling through `wakeirq` and `wakeup_event_action`.
- Dependencies/integration: combines gpiolib descriptors, IRQ core, hrtimers, delayed work, input core, platform data or firmware nodes, and PM wakeup APIs.
- Risks: behavior splits into two substantially different paths: GPIO-backed buttons vs IRQ-only buttons; disable/enable is only allowed for non-shared IRQ buttons marked `can_disable`; wakeup can temporarily swap to a dedicated wake IRQ and reprogram edge type, so board descriptions must be accurate.
- Study notes: debounce can be hardware-backed, hrtimer-backed, or delayed-work-backed depending on GPIO capabilities; GPIO-backed buttons report actual sampled state, while IRQ-only buttons synthesize a release after `release_delay`.

## `sources/bpf-next/drivers/input/keyboard/gpio_keys_polled.c`
- Purpose: polled counterpart to `gpio_keys.c` for GPIO lines without interrupt capability, with support for key/relative/absolute events.
- Important symbols/config: `struct gpio_keys_polled_dev`, per-button `last_state/count/threshold`, DT parsing via `gpio_keys_polled_get_devtree_pdata()`, mandatory `poll-interval`, optional `debounce-interval`.
- Dependencies/integration: uses polled input, GPIO descriptors or legacy GPIO numbers, `gpio_keys_platform_data`, and firmware child nodes.
- Risks: wakeup is explicitly unsupported; debounce is implemented as a poll-count threshold, so latency and event repetition depend on poll interval; relative/absolute buttons require zeroing unseen axes after each poll.
- Study notes: `gpio_keys_polled_check_state()` is used both at startup and during steady-state polling; EV_ABS ranges are synthesized from all buttons sharing the same ABS code.

## `sources/bpf-next/drivers/input/keyboard/hil_kbd.c`
- Purpose: serio driver for HP-HIL keyboards and pointing devices/tablets, including discovery via HIL command records and runtime packet decoding.
- Important symbols/config: `struct hil_dev`; packet accumulator `data[]` with `idx4`; discovery buffers `idd/rsc/exd/rnm`; keyboard tables `hil_kbd_set1`, `hil_kbd_set3`; mode split between `hil_dev_handle_kbd_events()` and `hil_dev_handle_ptr_events()`.
- Dependencies/integration: depends on HIL protocol definitions from `linux/hil.h`, serio transport, completions for command responses, and input core registration.
- Risks: discovery is synchronous and depends on command-response packets arriving correctly; combo devices are rejected; Set 2 keyboard translation is effectively user-defined/not populated here; pointer decoding assumes HIL metadata correctly describes axis width/count and button encoding.
- Study notes: the interrupt handler reconstructs 32-bit HIL packets a byte at a time; keyboard setup enables HIL autorepeat with `HIL_CMD_EK1`; pointer setup distinguishes absolute vs relative devices and remaps mouse buttons to left/middle/right when appropriate.
