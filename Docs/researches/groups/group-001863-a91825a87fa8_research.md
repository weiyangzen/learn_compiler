## `sources/bpf-next/drivers/hid/hid-mcp2200.c`
- Purpose: HID transport driver for the Microchip MCP2200 USB-to-GPIO bridge, exposing its 8 pins as a `gpio_chip`.
- Important symbols: raw command IDs (`SET_CLEAR_OUTPUTS`, `CONFIGURE`, `READ_ALL`), packed report structs, `struct mcp2200` state cache, and `template_chip` wiring Linux GPIO callbacks to HID commands.
- Dependencies: Linux HID core, GPIO subsystem, `completion` for request/response synchronization, and `hid-ids.h` for VID/PID matching.
- Integration role: `mcp2200_probe()` starts HID I/O, registers the GPIO chip, and `mcp2200_raw_event()` converts interrupt input reports into cached device state plus completion wakeups.
- Behavior notes: direction changes use `CONFIGURE`, which resets the chip, so `mcp_set_direction()` replays output state afterward; `READ_ALL` is the only synchronized read path and refreshes cached baud/default/alt-pin fields.
- Risks: `mcp_get()` ignores errors from `mcp_get_multiple()` and converts failures to a boolean result; `mcp_set_direction()` ignores the return value of the final state rewrite; protocol handling assumes every command/response is exactly 16 bytes and serialized through one shared `hid_report` buffer.
- Study notes: the driver is mostly a thin HID-to-GPIO adapter; the key control flow is `gpio_chip op -> HID output report -> raw_event completion -> cached state`.

## `sources/bpf-next/drivers/hid/hid-mcp2221.c`
- Purpose: HID driver for MCP2221A, exposing it as a USB-I2C master plus optional GPIO and IIO ADC/DAC interfaces.
- Important symbols/config: module params `gpio_mode_enforce` and `i2c_clk_freq`; `struct mcp2221` centralizes HID buffers, request state, I2C adapter, GPIO chip, delayed IIO init, and optional ADC/DAC state.
- Dependencies: HID core, I2C core, GPIOLIB, optional IIO, completions/mutexes, and report decoding in `mcp2221_raw_event()`.
- Integration role: probe starts HID I/O, sets the MCP2221 I2C clock divisor, registers a Linux `i2c_adapter`, optionally registers GPIO lines, and optionally schedules delayed SRAM/flash reads to surface ADC/DAC channels as IIO devices.
- Protocol shape: all commands are synchronous through `mcp_send_data_req_status()`, with `raw_event` parsing multiple response families (`I2C_*`, `GPIO_*`, SRAM, flash) and storing results into `status`, `rxbuf`, `mode[]`, ADC, and DAC fields.
- Risks: `mcp_set_i2c_speed()` always returns `0` even when the request failed, so probe cannot reliably detect speed setup failure; `mcp_gpio_direction_output()` ignores the return value from `mcp_gpio_set()`; `mcp2221_check_gpio_pinfunc()` and `devm_iio_device_register()` results are not checked by callers; `mcp_init_work()` uses a function-local `static int retries`, which is shared across devices and invocations.
- Study notes: split the file into three layers when reading: HID RPC helpers, I2C/SMBus transaction emulation, then optional GPIO/IIO frontends. The `raw_event` decoder is the authoritative map for how status bytes are interpreted.

## `sources/bpf-next/drivers/hid/hid-megaworld.c`
- Purpose: adds rumble/force-feedback support for Mega World controllers.
- Important symbols: `struct mwctrl_device` stores the chosen output report and pointers to “weak” and “strong” report fields; `mwctrl_play()` writes scaled magnitudes and sends `HID_REQ_SET_REPORT`.
- Dependencies: HID input integration and memless FF (`input_ff_create_memless`).
- Integration role: `mwctrl_probe()` starts generic HID input handling without `HID_CONNECT_FF`, then `mwctrl_init()` validates the output report layout and installs a custom FF handler on the first input device.
- Assumptions: four output fields must exist; field 0 is forced to `0x02`, field 1 is constant zero, fields 2/3 carry rumble strengths.
- Risks: only the first HID input is used; the driver is tightly coupled to a specific report layout and field ordering; no dynamic descriptor interpretation beyond minimal validation.
- Study notes: this is a minimal “augment generic input with one output report” driver, useful as a template for simple HID force-feedback support.

## `sources/bpf-next/drivers/hid/hid-mf.c`
- Purpose: force-feedback support for several Mayflash controller adapters that enumerate with DragonRise IDs.
- Important symbols: `struct mf_device` wraps the output report; `mf_play()` rescales 16-bit rumble magnitudes to 8-bit report values; `mf_init()` walks output reports and corresponding input devices.
- Dependencies: HID core, memless FF, and Mayflash-specific VID/PID table with optional `HID_QUIRK_MULTI_INPUT`.
- Integration role: probe applies quirks, starts generic HID handling with FF disabled, then binds each output report to one input device and installs a rumble callback.
- Behavior notes: initialization zeroes the two rumble bytes and sends an initial report for each adapter port.
- Risks: pairing between output reports and input devices depends on list order matching hardware expectations; initialization aborts on the first malformed report/input mismatch; the driver assumes field 0 has at least two values per report.
- Study notes: compared with `hid-megaworld.c`, this one handles multi-input adapters by iterating report and input lists in lockstep.

## `sources/bpf-next/drivers/hid/hid-microsoft.c`
- Purpose: quirk driver for assorted Microsoft devices, combining descriptor fixups, custom key mappings, event rewriting, and Bluetooth Xbox-style rumble.
- Important symbols: quirk bits (`MS_ERGONOMY`, `MS_PRESENTER`, `MS_RDESC`, `MS_SURFACE_DIAL`, `MS_QUIRK_FF`, etc.), `struct ms_data`, and `struct xb1s_ff_report` for Bluetooth controller rumble.
- Dependencies: HID core/input mapping callbacks, workqueues for asynchronous FF sending, and `hid-ids.h` device matching.
- Integration role: `ms_probe()` sets HID quirks before parse/start, `ms_report_fixup()` patches one descriptor, `ms_input_mapping()` / `ms_event()` rewrite vendor usages to Linux key events, and `ms_init_ff()` adds rumble to supported Bluetooth controllers.
- Behavior notes: ergonomics keyboards use Microsoft vendor usages for extra keypad/media behavior; Surface Dial ignores several axes/usages; FF uses report ID 3 with magnitudes scaled into a 0..100 range and sent from a worker.
- Risks: `ms_event()` uses a function-local `static unsigned int last_key`, so F14-F18 release tracking is shared across all devices; report fixup is byte-offset-specific; FF init failures are logged but non-fatal, which preserves basic input while silently dropping rumble.
- Study notes: read this as a classic HID quirk driver: descriptor fixup first, mapping overrides second, runtime event fixes third, optional device-specific output support last.

## `sources/bpf-next/drivers/hid/hid-monterey.c`
- Purpose: small quirk driver for a Monterey/Genius keyboard with a malformed report descriptor and a few nonstandard consumer usages.
- Important symbols: `mr_report_fixup()` changes a descriptor usage page byte, and `mr_input_mapping()` maps specific consumer usages to application-launch/stop keys.
- Dependencies: HID core input-mapping and descriptor-fixup hooks only.
- Integration role: leaves most behavior to generic HID input, intervening only for one device ID.
- Risks: descriptor repair is a hardcoded byte-offset patch (`rdesc[29:30]`), so it is fragile to firmware variation.
- Study notes: this is representative of low-complexity HID quirk drivers where the main logic is in descriptor normalization, not event handling.

## `sources/bpf-next/drivers/hid/hid-multitouch.c`
- Purpose: the generic Linux HID multitouch driver for many touchscreens/touchpads, with large device-class and quirk tables plus custom report parsing.
- Important symbols/configuration: `MT_QUIRK_*` flags, `struct mt_class`, per-application state in `struct mt_application`, per-contact field binding in `struct mt_usages`, report metadata in `struct mt_report_data`, and per-device state in `struct mt_device`.
- Dependencies: HID core, input-mt, timers, sysfs, PM callbacks, and `hid-haptic.h` for haptic touchpad extensions.
- Integration role: probe chooses a class from `mt_devices[]`, forces HID quirks (`NO_INPUT_SYNC`, `INPUT_PER_APP`, sometimes `MULTI_INPUT`), parses reports into internal structures, sets feature reports via `mt_set_modes()`, and then owns the touch event/report pipeline through `input_mapping`, `event`, and `report` callbacks.
- Behavior notes: the driver distinguishes HID applications/reports, binds raw HID fields to logical contact slots, computes slot numbers via multiple policies, supports sticky-finger timeout recovery, allows runtime quirk overrides via sysfs `quirks`, and includes device-specific fixes such as Goodix descriptor patching and Yoga Book 9i report filtering/naming.
- Risks: this file is highly stateful and concurrency-sensitive (`mt_io_flags`, timer-driven releases, report aggregation across packets); behavior depends heavily on class/quirk combinations; the `quirks` sysfs knob can radically change runtime semantics; many code paths rely on pointer-identity defaults (`DEFAULT_ZERO/TRUE/FALSE`) rather than explicit validity flags.
- Study notes: the clean way to read it is `probe/class selection -> input mapping/build field bindings -> raw HID event capture -> report-time frame assembly -> slot processing -> input sync`. The large VID/PID table mainly selects quirk presets, not separate implementations.

## `sources/bpf-next/drivers/hid/hid-nintendo.c`
- Purpose: full protocol driver for Nintendo Switch Joy-Cons, Pro Controllers, Charging Grip, and several Nintendo Switch Online controllers, with input, IMU, rumble, LEDs, and battery reporting.
- Important symbols/configuration: extensive report/subcommand constants, `struct joycon_ctlr` state machine, button-mapping tables per controller type, synchronous send path (`joycon_hid_send_sync`, waitqueue, `output_mutex`), calibration helpers, rumble queue/worker, and separate IMU input creation.
- Dependencies: HID core/raw HID I/O, input subsystem, LEDs, power_supply, IDA allocation, workqueues, waitqueues, spinlocks, and optional `CONFIG_NINTENDO_FF`.
- Integration role: probe starts HID raw I/O, initializes controller protocol state, performs USB handshake when applicable, fetches controller info/calibration over subcommands/SPI flash, enables IMU/rumble/report mode, then registers Linux input devices, LED class devices, and a battery power-supply node.
- Behavior notes: protocol replies are matched synchronously by message type and subcommand ID; controller “type” comes from device info rather than only VID/PID; IMU data is exposed as a separate input device with timestamp reconstruction heuristics; rumble uses queued periodic output reports plus frequency/amplitude encoding tables.
- Risks: command transmission reliability depends on timing heuristics (`joycon_enforce_subcmd_rate`) tied to observed input report cadence; IMU timestamping is heuristic and compensates for dropped packets based on averaged report deltas; many protocol parsers assume fixed byte layouts and sufficient report sizes; USB handshake fallback logic treats failed handshake as a likely Bluetooth-style case except for charging grip.
- Study notes: the file is easiest to follow by subsystem: transport/send-reply matching, controller identification/calibration, input parsing, rumble, LEDs/power, then probe/suspend/resume. `joycon_parse_report()` is the main runtime fan-out.

## `sources/bpf-next/drivers/hid/hid-nti.c`
- Purpose: descriptor-fixup driver for the NTI USB-SUN adapter used with legacy Sun keyboards.
- Important symbols: `nti_usbsun_report_fixup()` patches two logical-maximum bytes from `0x65` to `0xe7`.
- Dependencies: HID descriptor-fixup hook only.
- Integration role: matches one USB VID/PID and otherwise leaves input behavior to generic HID handling.
- Risks: purely byte-offset-based fixup, so it is only safe for the expected descriptor shape/size.
- Study notes: another very small HID quirk driver; the whole point is correcting a malformed descriptor early enough that generic keyboard handling works.

## `sources/bpf-next/drivers/hid/hid-ntrig.c`
- Purpose: custom HID driver for N-Trig touchscreens, handling pen vs touch, multitouch grouping, duplicate usages, and tunable activation/deactivation filtering.
- Important symbols/configuration: module params (`min_width`, `min_height`, `activate_slack`, `deactivate_slack`, `activation_width`, `activation_height`), `struct ntrig_data`, sysfs attributes mirroring those thresholds, and the multitouch state machine inside `ntrig_event()`.
- Dependencies: HID core, USB control transfers for firmware-version query, `usbhid`, sysfs, and input-mt helpers.
- Integration role: probe optionally adds `HID_QUIRK_MULTI_INPUT|HID_QUIRK_NO_INIT_REPORTS`, starts HID input, validates/repairs feature-report “mode”, publishes firmware version, and exports tuning knobs through sysfs. Runtime event handling filters raw touch contacts and emits both single-touch emulation and MT events.
- Behavior notes: `field->physical` is used to distinguish pen/single-touch paths from logical multitouch collections; vendor usages `0xff000001` and `0xff000002` delimit MT groups and contact footers; activation/deactivation slack delays touch transitions to reduce false contacts.
- Risks: parsing relies on undocumented vendor-specific footer semantics and exact report ordering; tuning parameters strongly affect behavior and can leave touch stuck or overly filtered; mode handling is non-obvious and tied to specific feature-report IDs.
- Study notes: the key reading target is `ntrig_event()`: it collects per-contact fields, interprets the footer, updates the activation state machine, and decides when to emit BTN_TOUCH / `input_mt_sync()` events.
