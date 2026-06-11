## `sources/bpf-next/drivers/input/joystick/sidewinder.c`
- Purpose: gameport/input driver for multiple Microsoft SideWinder families, including 3D Pro, GamePad, Precision Pro, Force Feedback Pro, FreeStyle Pro, and Force Feedback Wheel.
- Important symbols: `struct sw` holds per-port state; `sw_read_packet()` is the timing-critical bitstream reader; `sw_parse()` converts raw packets into input events; `sw_connect()` probes, identifies mode/type, allocates up to 4 `input_dev`s.
- Configuration/protocol: a large set of magic timing constants (`SW_START`, `SW_STROBE`, `SW_TIMEOUT`, etc.) drives packet sampling and 3D Pro reinitialization heuristics. `sw_abs`, `sw_bit`, `sw_btn`, and `sw_hat_to_axis` are the per-device ABI tables.
- Dependencies/integration: uses `gameport` raw mode plus the input core; registers a `gameport_driver` and starts/stops polling from `input_dev` open/close.
- Risks: very timing-sensitive busy loops under `local_irq_save()`; several recovery heuristics for broken 3D Pro packets are fragile; type detection depends on packet length/mode guesses and can misclassify edge cases.
- Study notes: `GB()`/`sw_get_bits()` are the central bit-extraction helpers; `sw_read()` shows the runtime error policy, including optimization disable/re-enable for 3D Pro; `sw_connect()` is the main place where protocol lengths are mapped to concrete models.

## `sources/bpf-next/drivers/input/joystick/spaceball.c`
- Purpose: serio/input driver for SpaceTec SpaceBall 2003/3003/4000 FLX devices.
- Important symbols: `struct spaceball`, `spaceball_interrupt()` for packet framing and escape handling, and `spaceball_process_packet()` for decoding axis/button/error packets.
- Configuration/protocol: packets are CR-terminated (`0x0d`), use `^` escaping for control characters, and have fixed packet-type formats (`'D'`, `'K'`, `'.'`, `'E'`, `'?'`). Axis values are signed big-endian 16-bit and decoded with `get_unaligned_be16()`.
- Dependencies/integration: built on `serio`; registers one `input_dev` with six absolute axes and device-specific button sets based on `serio->id.id`.
- Risks: framing is entirely stream-based, so dropped bytes can poison a packet until the next terminator; oversized packets are silently truncated at `SPACEBALL_MAX_LENGTH`; error logging uses raw packet content with minimal validation.
- Study notes: the `switch (id)` in `spaceball_connect()` shows how capabilities vary by model; the escape-state machine in `spaceball_interrupt()` is the key to understanding on-wire format handling.

## `sources/bpf-next/drivers/input/joystick/spaceorb.c`
- Purpose: serio/input driver for SpaceTec SpaceOrb 360 and Avenger 6DOF controllers.
- Important symbols: `spaceorb_interrupt()` performs packet resync on the high bit, `spaceorb_process_packet()` validates checksum and decodes reset/data/error packets.
- Configuration/protocol: packets are XOR-checksummed; `'D'` packets contain obfuscated axis bytes XORed with `"SpaceWare"` before unpacking six 10-bit signed values; `'K'` is button-only, `'R'` is reset/info, `'E'` is device error.
- Dependencies/integration: integrates through `serio` and registers one input device with 6 axes and 6 buttons.
- Risks: bit-packing is dense and hard to audit; if byte alignment is lost, parsing waits for the next high-bit packet start; checksum failure just drops the packet without diagnostics.
- Study notes: the axis unpacking math in `spaceorb_process_packet()` is the main protocol knowledge; the button and axis tables near the top define the user-visible mapping.

## `sources/bpf-next/drivers/input/joystick/stinger.c`
- Purpose: serio/input driver for the Gravis Stinger gamepad.
- Important symbols: `stinger_interrupt()` buffers fixed 4-byte packets; `stinger_process_packet()` maps bytes into 10 buttons and 2 axes.
- Configuration/protocol: packets are always 4 bytes; axis sign bits live in `data[0]` while magnitude is split across `data[1]`/`data[2]`; button bits are spread across `data[0]` and `data[3]`.
- Dependencies/integration: simple `serio_driver`; one `input_dev` with `EV_KEY` and `EV_ABS`.
- Risks: no explicit resynchronization strategy beyond consuming every 4 bytes, so a lost serial byte shifts decoding until the stream naturally realigns.
- Study notes: good small example of old input drivers that do direct bitfield-to-event translation with almost no abstraction.

## `sources/bpf-next/drivers/input/joystick/tmdc.c`
- Purpose: gameport/input driver for ThrustMaster DirectConnect/BSP devices, supporting up to two ports on one gameport.
- Important symbols: `struct tmdc_model` is the model/capability table; `tmdc_read_packet()` samples both logical ports in one timing loop; `tmdc_setup_port()` builds per-port `input_dev`s from model data.
- Configuration/protocol: uses fixed byte positions (`tmdc_byte_a`, `tmdc_byte_d`) and model-dependent axis/button tables (`tmdc_abs*`, `tmdc_btn_*`). Device identity comes from `TMDC_BYTE_ID` and packet definition bytes.
- Dependencies/integration: raw `gameport` access plus polled input devices; `tmdc_connect()` probes and conditionally instantiates port 0/1.
- Risks: parser and model logic are table-heavy and sensitive to bad definitions. Two visible code smells: `tmdc_parse_packet()` returns early when an axis entry is `< 0`, which can skip later hats/buttons for `TMDC_MODE_AT`; `tmdc_setup_port()` formats `phys` with loop variable `i` rather than `idx`, so the path suffix looks suspicious.
- Study notes: start with `tmdc_models[]`, then read `tmdc_setup_port()` and `tmdc_parse_packet()` together; that is where the abstract model description becomes concrete input capabilities and runtime decoding.

## `sources/bpf-next/drivers/input/joystick/turbografx.c`
- Purpose: parport/input driver for TurboGraFX multisystem joysticks connected through a parallel-port interface.
- Important symbols: module parameters `map`, `map2`, `map3` describe port/device layout; `tgfx_timer()` polls devices; `tgfx_attach()` parses configuration and registers up to 7 `input_dev`s per parport.
- Configuration/protocol: no autodetection; the user supplies `<parport#>,<js1>...<js7>` button-count maps. Polling reads parport status/control lines and maps them into `ABS_X`, `ABS_Y`, and up to 5 buttons.
- Dependencies/integration: uses `parport`, a periodic `timer_list`, and input open/close hooks to claim/release the shared port.
- Risks: entirely configuration-driven, so bad module parameters fail late; shared port ownership and timer lifecycle matter; hardware semantics depend on status/control inversion (`^ 0x7f`, `^ 0x04`).
- Study notes: `tgfx_open()`/`tgfx_close()` show resource ownership; `tgfx_attach()` is the only place where device count and button capability are derived.

## `sources/bpf-next/drivers/input/joystick/twidjoy.c`
- Purpose: serio/input driver that treats the RS232 Handykey Twiddler as a joystick with buttons plus tilt axes.
- Important symbols: `twidjoy_buttons[]` defines the button-chord layout; `twidjoy_interrupt()` uses per-byte MSB patterns for packet sync; `twidjoy_process_packet()` decodes 14 button bits and two signed tilt axes.
- Configuration/protocol: packets are 5 bytes, with the first byte having MSB 0 and the rest MSB 1; front-row chord fields select one of three buttons per row, while thumb buttons are single-bit flags.
- Dependencies/integration: `serio` transport with one `input_dev` exposing many keys plus `ABS_X`/`ABS_Y`.
- Risks: decoding assumes the device’s mutually-exclusive chord encoding is always respected; there is no checksum, only framing by MSB convention.
- Study notes: the `twidjoy_button_spec` table is the core documentation for how button groups map to Linux key codes.

## `sources/bpf-next/drivers/input/joystick/walkera0701.c`
- Purpose: parport/input driver for the Walkera WK-0701 transmitter, decoding pulse timing from the parallel-port ACK line.
- Important symbols: singleton `w_dev`; `walkera0701_irq_handler()` measures pulse widths; `timer_handler()` samples ACK after a delay; `walkera0701_parse_frame()` validates checksums and extracts 8 channel values.
- Configuration/protocol: timing constants (`SYNC_PULSE`, `BIN0_PULSE`, `BIN1_PULSE`, analog pulse windows) define frame sync and per-symbol decoding. One module parameter selects the parport number.
- Dependencies/integration: uses `parport`, IRQ callbacks, and `hrtimer`; registers one input device with multiple analog axes plus `BTN_GEAR_DOWN`.
- Risks: global single-device design; protocol decoding is highly timing-sensitive; `walkera0701_parse_frame()` reports events but never calls `input_sync()`, which looks like a visible behavioral gap.
- Study notes: read `walkera0701_irq_handler()` and `walkera0701_parse_frame()` together; this driver is mostly a pulse-decoder with thin input glue around it.

## `sources/bpf-next/drivers/input/joystick/warrior.c`
- Purpose: serio/input driver for the Logitech WingMan Warrior.
- Important symbols: `warrior_lengths[]` maps packet subtype to length; `warrior_interrupt()` resynchronizes on bytes with bit 7 set; `warrior_process_packet()` handles button, XY, and throttle/spinner/hat packets.
- Configuration/protocol: packets are typed by the high nibble of the first byte; spinner is exposed as `REL_DIAL`, while hat directions are mapped to `ABS_HAT0X/Y`.
- Dependencies/integration: `serio` transport; one input device with `EV_KEY`, `EV_REL`, and `EV_ABS`.
- Risks: parser ignores unknown packet types by giving them length 0; correctness depends on the subtype-length table staying aligned with device protocol.
- Study notes: this is a compact example of multi-packet-state decoding, where no single packet contains the full controller state.

## `sources/bpf-next/drivers/input/joystick/xpad.c`
- Purpose: USB/input driver for original Xbox, Xbox 360, Xbox 360 wireless receiver, and Xbox One-compatible controllers, including many third-party devices.
- Important symbols: `xpad_device[]` is the large VID/PID-to-mapping table; `struct usb_xpad` holds USB, input, output-queue, init-sequence, and wireless-presence state; packet handlers are split across `xpad_process_packet()`, `xpad360_process_packet()`, `xpad360w_process_packet()`, and `xpadone_process_packet()`.
- Configuration/protocol: mapping flags (`MAP_DPAD_TO_BUTTONS`, `MAP_TRIGGERS_TO_BUTTONS`, `MAP_PADDLES`, etc.) define ABI differences. Xbox One initialization depends on ordered `xboxone_init_packets[]` and GIP command constants. Optional features depend on `CONFIG_JOYSTICK_XPAD_FF` and `CONFIG_JOYSTICK_XPAD_LEDS`.
- Dependencies/integration: USB interrupt IN/OUT URBs, input core, optional FF and LED subsystems, RCU/workqueue handling for 360 wireless controller presence, suspend/resume hooks, and output packet scheduling through a small ring.
- Risks: very table- and quirk-driven; packet decoding relies on hard-coded offsets and firmware-dependent `packet_type`; output sequencing is concurrency-sensitive (`spinlock`, anchored URBs, delayed init, workqueue). The ID tables are intended to stay sorted and are easy to regress.
- Study notes: start with `xpad_probe()` to see type/mapping selection, then the per-generation packet handlers, then the output path (`xpad_prepare_next_*`, `xpad_irq_out()`, init packets). This file is the transport, quirk, and ABI hub for the driver.

## `sources/bpf-next/drivers/input/joystick/zhenhua.c`
- Purpose: serio/input driver for RC transmitters speaking the 5-byte Zhen Hua protocol.
- Important symbols: `zhenhua_interrupt()` handles packet sync and bit reversal; `zhenhua_process_packet()` reports four analog channels.
- Configuration/protocol: wire bytes are bit-reversed before storage (`bitrev8()`); raw sync byte is `0xef`, which becomes `0xf7` after reversal, matching the comment. The remaining bytes are direct axis samples.
- Dependencies/integration: `serio` transport; one input device exposing `ABS_X`, `ABS_Y`, `ABS_Z`, and `ABS_RZ`.
- Risks: no checksum or range validation beyond sync-byte detection; any framing loss relies on seeing the next sync byte.
- Study notes: this is effectively the smallest possible serial joystick parser in the set, useful as a baseline against the more complex protocol drivers nearby.

## `sources/bpf-next/drivers/input/keyboard/Kconfig`
- Purpose: Kconfig menu for input keyboard drivers.
- Important symbols/configuration: `menuconfig INPUT_KEYBOARD` gates the menu; each visible driver gets a `config KEYBOARD_*` symbol with dependency/select rules and module name help text.
- Dependencies/integration: visible subset includes `KEYBOARD_ADC`, `KEYBOARD_ADP5520`, `KEYBOARD_ADP5585`, `KEYBOARD_ADP5588`, and `KEYBOARD_AMIGA`, each matching source files in this work item. Several entries pull in shared helpers such as `INPUT_MATRIXKMAP`, `GPIOLIB`, `REGMAP_I2C`, and `SERIO`.
- Risks: Kconfig symbol names must stay aligned with the Makefile object mappings and each driver’s actual dependencies; subtle `select` use can broaden build reach.
- Study notes: for this subset, this file is the source of truth for build-time enablement and required subsystem dependencies, not runtime behavior.

## `sources/bpf-next/drivers/input/keyboard/Makefile`
- Purpose: maps `CONFIG_KEYBOARD_*` symbols to object files for the keyboard subdirectory.
- Important symbols/configuration: visible entries bind `CONFIG_KEYBOARD_ADC` to `adc-keys.o`, `CONFIG_KEYBOARD_ADP5520` to `adp5520-keys.o`, `CONFIG_KEYBOARD_ADP5585` to `adp5585-keys.o`, `CONFIG_KEYBOARD_ADP5588` to `adp5588-keys.o`, and `CONFIG_KEYBOARD_AMIGA` to `amikbd.o`.
- Dependencies/integration: this is the build-system bridge from Kconfig to compilation.
- Risks: any rename or symbol drift between Kconfig, source filenames, and module aliases breaks builds or silently drops drivers from the build.
- Study notes: useful mostly for confirming the exact config symbol/object pairing of the visible keyboard drivers.

## `sources/bpf-next/drivers/input/keyboard/adc-keys.c`
- Purpose: platform/input driver for resistor-ladder buttons read through an IIO voltage channel.
- Important symbols: `struct adc_keys_state`; `adc_keys_poll()` reads the ADC, finds the nearest configured key threshold, and emits key events; `adc_keys_load_keymap()` builds the threshold/keycode map from firmware child nodes.
- Configuration/protocol: firmware properties include `"keyup-threshold-microvolt"`, optional `"poll-interval"`, optional `"autorepeat"`, and child properties `"press-threshold-microvolt"` plus `"linux,code"`. Values are converted from microvolts to millivolts before comparison.
- Dependencies/integration: platform driver with OF match `"adc-keys"`; depends on IIO consumer APIs and input polling (`input_setup_polling()`).
- Risks: nearest-threshold matching has no hysteresis besides the explicit keyup threshold, so close voltages can chatter; ADC read errors forcibly release any pressed key.
- Study notes: the driver is configuration-heavy and code-light; most behavior is determined by firmware thresholds rather than logic in the file.

## `sources/bpf-next/drivers/input/keyboard/adp5520-keys.c`
- Purpose: keypad driver for ADP5520 PMICs, implemented as a platform child of the ADP5520 MFD.
- Important symbols: `struct adp5520_keys`; `adp5520_keys_notifier()` consumes ADP5520 keypad press/release events via the MFD notifier chain; `adp5520_keys_report_event()` maps a bitmask to `input_report_key()` calls.
- Configuration/protocol: requires platform data (`struct adp5520_keys_platform_data`) containing row/column masks, keymap, and repeat policy. Hardware event bits are read from `ADP5520_KP_INT_STAT_*` and `ADP5520_KR_INT_STAT_*`.
- Dependencies/integration: depends on `linux/mfd/adp5520.h` helper functions like `adp5520_read()`, `adp5520_set_bits()`, and notifier registration. Registers one input device and configures PMIC GPIO/keypad routing.
- Risks: not firmware-described; hard dependency on correct platform data; reads/writes to the parent device are only lightly error-checked, and double-read clearing semantics are protocol-critical.
- Study notes: this driver is mostly a notifier adapter from MFD interrupts into the input subsystem.

## `sources/bpf-next/drivers/input/keyboard/adp5585-keys.c`
- Purpose: keypad driver for ADP5585/ADP5589 devices, implemented as a platform child of the ADP5585 MFD.
- Important symbols: `struct adp5585_kpad_chip` describes per-chip row/col/event ranges; `adp5585_keys_parse_fw()` parses `"adi,keypad-pins"` and builds a matrix keymap; `adp5585_keys_ev_handle()` converts notifier events into matrix key presses/releases.
- Configuration/protocol: firmware chooses the actual row/column pins, and optional unlock/reset special-event arrays from the parent MFD state are validated against that selection. Sparse physical pin selections are allowed, so the logical matrix can contain holes.
- Dependencies/integration: uses `matrix_keypad_build_keymap()`, `blocking_notifier_chain_register()`, and parent `struct adp5585_dev` state including `regmap`, `regs`, `pin_usage`, and special-event arrays.
- Risks: row/column shape is inferred from the highest enabled pin, so sparse pin sets can create unintuitive logical coordinates; shared `pin_usage` must remain coherent across sibling functions.
- Study notes: the main design is “firmware pin mask + notifier events” rather than direct IRQ handling inside the driver.

## `sources/bpf-next/drivers/input/keyboard/adp5588-keys.c`
- Purpose: combined I2C keypad and GPIO-expander driver for ADP5588/ADP5587.
- Important symbols: `struct adp5588_kpad` carries keypad, GPIO, IRQ, and unlock state; `adp5588_fw_parse()` handles matrix and unlock-key properties; `adp5588_report_events()` decodes queued key/GPI events; `adp5588_gpio_add()` exposes unused pins as a gpiochip with optional nested IRQ support.
- Configuration/protocol: firmware may describe keypad rows/cols, `"adi,unlock-keys"`, `"autorepeat"`, optional reset GPIO, and optional interrupt-controller role. Early silicon gets a delayed-readout workaround based on `DEV_ID` revision. Key events come from `KEY_EVENTA..J`, GPIO/keypad muxing from `KP_GPIO*`.
- Dependencies/integration: I2C SMBus byte data, input matrix helpers, GPIO subsystem, nested GPIO IRQs, regulator/reset GPIO support, and threaded IRQ handling.
- Risks: this is a stateful mixed-function driver with several sharp edges. Visible issues include `adp5588_gpio_set_config()` using `kpad->pull_dis[bank] &= bit` in the pull-up-enable path, which looks like a bad bit-clear operation, and `kpad->delay` being assigned with `msecs_to_jiffies()` but later used as milliseconds in `ktime_add_ms()`.
- Study notes: read it in three passes: keypad parsing/setup, GPIO export/IRQ plumbing, then runtime event handling. It is both an input driver and a GPIO/IRQ provider.

## `sources/bpf-next/drivers/input/keyboard/amikbd.c`
- Purpose: Amiga platform keyboard driver using direct CIAA serial-port hardware access.
- Important symbols: `amikbd_keycode[]` is the Amiga-to-Linux key table used during console keymap rewrite; `amikbd_interrupt()` performs the keyboard handshake and reports scancodes; `amikbd_init_console_keymaps()` rewrites VT maps at init when `CONFIG_VT` is enabled.
- Configuration/protocol: scancodes are active-low, release is encoded in bit 0, and codes `>= 0x78` are treated as keyboard/controller status messages. Caps Lock is handled specially as a toggle that emits press+release immediately.
- Dependencies/integration: tightly coupled to Amiga architecture headers and interrupts (`ciaa`, `IRQ_AMIGA_CIAA_SP`); registers as a platform driver named `"amiga-keyboard"`.
- Risks: hardware-specific direct register programming leaves no abstraction margin; reported key values are Amiga scan indices rather than a conventional per-device keymap setup, so behavior depends on surrounding input/console expectations.
- Study notes: this file is half hardware handshake, half legacy VT/keymap compatibility glue; the `CONFIG_VT` block matters if studying boot-console behavior.
