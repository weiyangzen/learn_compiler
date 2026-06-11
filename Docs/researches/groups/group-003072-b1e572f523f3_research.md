## `sources/bpf-next/drivers/platform/chrome/cros_ec_uart.c`
- Purpose: serdev-based ChromeOS EC transport over UART. It plugs a `cros_ec_device` into the common EC core and implements packet transfer via `pkt_xfer`.
- Important symbols: `EC_MSG_DEADLINE_MS` bounds response wait time; `response_info` tracks in-flight RX state; `cros_ec_uart_rx_bytes()` accumulates fragmented UART callbacks and derives expected packet length from `struct ec_host_response`; `cros_ec_uart_pkt_xfer()` sends, waits, validates checksum, and copies payload into `ec_msg->data`.
- Dependencies/config: ACPI is effectively required in probe flow because `cros_ec_uart_acpi_probe()` populates baud/flowcontrol/IRQ from serial-bus and GPIO resources. Uses serdev, `cros_ec_prepare_tx()`, `cros_ec_register()`, and PM helpers from the Chrome EC core.
- Integration role: transport adapter between UART-attached EC hardware and higher-level Chrome EC protocol users. `receive_buf` is the only RX hook; probe registers OF and ACPI match tables.
- Risks: single shared `response_info` means one in-flight command model only; timeout/partial-callback behavior is subtle; RX “out of band” bytes are dropped once `resp->data` is nulled; length is trusted from header before checksum validation, so oversize handling relies on `max_size` guard.
- Study notes: follow the send path `cros_ec_prepare_tx()` -> `serdev_device_write_buf()` -> wait queue -> checksum/result handling, and the ACPI resource path for serial configuration.

## `sources/bpf-next/drivers/platform/chrome/cros_ec_vbc.c`
- Purpose: exposes ChromeOS vboot context NVRAM to userspace through a sysfs binary attribute.
- Important symbols: `vboot_context_read()` sends `EC_CMD_VBNV_CONTEXT` with `EC_VBNV_CONTEXT_OP_READ`; `vboot_context_write()` sends `..._OP_WRITE`; `BIN_ATTR_RW(vboot_context, 16)` publishes a fixed-size 16-byte blob under sysfs group `vbc`.
- Dependencies/config: depends on parent `cros_ec_dev`/`cros_ec_device` and EC command definitions from `cros_ec_commands.h`; uses `cros_ec_cmd_xfer_status()`.
- Integration role: small platform child driver that adds/removes a sysfs group on the EC class device rather than on its own platform device.
- Risks: write path ignores `pos` and requires exact 16-byte writes; read path always returns full response size regardless of `count`/`pos`, so behavior relies on bin_attribute/sysfs conventions; kmalloc payload sizing is hand-managed.
- Study notes: the driver is mostly ABI glue; the key interface is the `vbc/vboot_context` sysfs binary file and the fixed EC command versioning.

## `sources/bpf-next/drivers/platform/chrome/cros_hps_i2c.c`
- Purpose: manages power for a ChromeOS human presence sensor over I2C, surfaced as a misc char device whose open count controls runtime PM.
- Important symbols: `struct hps_drvdata` holds client, miscdevice, and enable GPIO; `hps_open()` calls `pm_runtime_resume_and_get()`, `hps_release()` calls `pm_runtime_put()`; runtime PM callbacks `hps_suspend()`/`hps_resume()` toggle the GPIO.
- Dependencies/config: I2C, ACPI ID `GOOG0020`, miscdevice, gpiod, runtime PM.
- Integration role: minimal userspace-visible handle named `cros-hps`; no read/write/ioctl API, only lifetime-based power control.
- Risks: device node name is global (`"cros-hps"`), so multiple devices would collide; remove path forcibly powers sensor back on to restore firmware default; no explicit synchronization beyond runtime PM.
- Study notes: probe preserves firmware-on state by requesting `enable` GPIO as `GPIOD_OUT_HIGH`, then powers off after registration.

## `sources/bpf-next/drivers/platform/chrome/cros_kbd_led_backlight.c`
- Purpose: keyboard backlight LED driver supporting two backends: ACPI methods and Chrome EC PWM commands via MFD child devices.
- Important symbols: `keyboard_led_drvdata` abstracts backend ops; ACPI backend uses `\_SB.KBLT.KBQC`/`.KBCM`; EC backend uses `EC_CMD_PWM_SET/GET_KEYBOARD_BACKLIGHT`; common probe registers LED class device `chromeos::kbd_backlight`.
- Dependencies/config: ACPI path under `CONFIG_ACPI`; EC path under `CONFIG_MFD_CROS_EC_DEV`; uses LED subsystem and optional MFD cell detection.
- Integration role: unifies legacy firmware-controlled backlight and EC-backed PWM control behind one LED classdev; probe chooses MFD-vs-match-data backend dynamically.
- Risks: ACPI getter returns `-EIO` cast as `enum led_brightness`; duplicate registration is mapped from `-EEXIST` to `-ENODEV`; backend selection depends on parentage and match data.
- Study notes: the core design is “policy-free dispatch table plus one LED registration”; follow `keyboard_led_is_mfd_device()` to see how the EC path is preferred.

## `sources/bpf-next/drivers/platform/chrome/cros_typec_altmode.c`
- Purpose: implements ChromeOS EC-backed USB Type-C altmode handling, especially DP and Thunderbolt, bridging EC mode control with Linux Type-C altmode objects.
- Important symbols: `cros_typec_altmode_data` stores deferred VDM response state; `cros_typec_altmode_enter()/exit()` issue `EC_CMD_TYPEC_CONTROL` enter/exit requests and schedule ACK VDMs; `cros_typec_displayport_vdm()` and `cros_typec_thunderbolt_vdm()` process incoming SVDMs; `cros_typec_displayport_status_update()` completes deferred DP status ACKs.
- Dependencies/config: Chrome EC Type-C layer (`cros_ec_typec.h`), Type-C altmode core, DP/TBT helper headers, workqueue and mutex. DP/TBT registration helpers are compiled only when corresponding `CONFIG_TYPEC_*_ALTMODE` is enabled.
- Integration role: higher-level EC Type-C driver uses this to register per-port altmodes and to forward/acknowledge VDMs while coordinating mux-driven state changes.
- Risks: deferred response state (`header`, `vdo_data`, `vdo_size`) is single-slot per altmode; work item uses pointers into owned structs, so lifecycle correctness depends on devm-managed altmode lifetime; some commands are ACKed without deeper validation.
- Study notes: the key split is “EC host command changes physical mode” versus “Linux altmode core needs protocol-visible VDM ACKs,” with workqueue serialization used to emit those VDMs.

## `sources/bpf-next/drivers/platform/chrome/cros_typec_altmode.h`
- Purpose: public interface for ChromeOS EC altmode registration helpers with config-dependent stubs.
- Important symbols: `cros_typec_register_displayport()`, `cros_typec_displayport_status_update()`, `cros_typec_register_thunderbolt()`.
- Dependencies/config: depends on `CONFIG_TYPEC_DP_ALTMODE` and `CONFIG_TYPEC_TBT_ALTMODE`; stubs fall back to plain `typec_port_register_altmode()` or no-op status update.
- Integration role: shields callers from ifdefs by providing functional implementations or simple fallbacks.
- Risks: stub `cros_typec_register_displayport()` dereferences `port->port`, so callers still need a valid `struct cros_typec_port` layout from elsewhere; no lifecycle helpers beyond registration.
- Study notes: this header encodes the intended layering: featureful EC-aware behavior when altmode support exists, simple registration otherwise.

## `sources/bpf-next/drivers/platform/chrome/cros_typec_switch.c`
- Purpose: controls Type-C muxes and retimers managed by the ChromeOS EC using Linux `typec_mux` and `typec_retimer` frameworks.
- Important symbols: `cros_typec_configure_mux()` maps Linux mux state to EC mux flags, clears/set-done events, sends `TYPEC_CONTROL_COMMAND_USB_MUX_SET`, then polls `EC_CMD_TYPEC_STATUS` up to 1s; `cros_typec_register_switches()` enumerates ACPI child nodes and registers per-port switch/retimer devices.
- Dependencies/config: ACPI child `_ADR` numbering, Chrome EC host commands, Type-C mux/retimer APIs.
- Integration role: platform child of the EC that exposes per-port mux primitives to the USB Type-C stack, translating abstract mode states to EC event-driven completion.
- Risks: polling loop is synchronous and can sleep up to 1s; port storage is fixed at `EC_USB_PD_MAX_PORTS`; error cleanup unregisters all already-registered switches; mode mapping only handles safe/USB/DP explicitly.
- Study notes: child node properties `mode-switch` and `retimer-switch` drive what gets registered, and EC event bits `PD_STATUS_EVENT_MUX_{0,1}_SET_DONE` are central to completion.

## `sources/bpf-next/drivers/platform/chrome/cros_typec_vdm.c`
- Purpose: helper logic for forwarding USB PD Vendor Defined Messages between the ChromeOS EC and Linux Type-C altmode layer.
- Important symbols: `cros_typec_handle_vdm_attention()` and `..._response()` fetch `EC_CMD_TYPEC_VDM_RESPONSE`, match altmodes by SVID/opos, and invoke `typec_altmode_attention()` or `typec_altmode_vdm()`; `port_amode_ops` provides `.enter` and `.vdm` methods that send VDM requests back through `TYPEC_CONTROL_COMMAND_SEND_VDM_REQ`.
- Dependencies/config: EC Type-C state (`struct cros_typec_data`, `typec_match_altmode()`), PD VDO macros, Linux altmode ops.
- Integration role: sits between EC event handling and altmode drivers for partner/port VDM traffic.
- Risks: attention handler loops until `vdm_attention_left` clears, but exits permanently on first unmatched altmode; `.enter` hardcodes `SVDM_VER_2_0`; payload copy starts at `vdo[i-1]`, so caller count semantics matter.
- Study notes: distinguish “port altmode ops used to send VDMs” from the separate altmode registration helpers in `cros_typec_altmode.c`.

## `sources/bpf-next/drivers/platform/chrome/cros_typec_vdm.h`
- Purpose: small header exposing VDM forwarding helpers and the port altmode ops object.
- Important symbols: `extern const struct typec_altmode_ops port_amode_ops;`, `cros_typec_handle_vdm_attention()`, `cros_typec_handle_vdm_response()`.
- Dependencies/config: includes Type-C altmode API; relies on `struct cros_typec_data` from included users.
- Integration role: shared declaration point for the EC Type-C stack.
- Risks: forward declarations are minimal; the header assumes includers already know `struct cros_typec_data`.
- Study notes: its significance is ABI within the driver subtree, not standalone logic.

## `sources/bpf-next/drivers/platform/chrome/cros_usbpd_logger.c`
- Purpose: periodic logger for ChromeOS EC USB-PD charger events, printing decoded PD log entries to the kernel log.
- Important symbols: delayed work `log_work` polls up to `CROS_USBPD_MAX_LOG_ENTRIES`; `ec_get_log_entry()` issues `EC_CMD_PD_GET_LOG_ENTRY`; `cros_usbpd_print_log_entry()` decodes several event types and renders timestamps from EC-relative units.
- Dependencies/config: parent `cros_ec_dev`, RTC time conversion, ordered workqueue, PD log structures/macros from EC command headers.
- Integration role: observational sidecar driver; consumes EC log ring and exposes it only via `pr_info()`.
- Risks: logs are polled every 60s, so visibility is delayed; decoding is partial and event-type dependent; repeated scheduling occurs both in worker tail and resume path.
- Study notes: buffer sizing macros are conservative and tied to EC response structs; the main value is the event-specific formatting logic.

## `sources/bpf-next/drivers/platform/chrome/cros_usbpd_notify.c`
- Purpose: distributes ChromeOS EC USB-PD related host events through a global blocking notifier chain, supporting both ACPI-notify and platform-event paths.
- Important symbols: exported `cros_usbpd_register_notify()` / `..._unregister_notify()`; `cros_usbpd_get_event_and_notify()` queries `EC_CMD_PD_HOST_EVENT_STATUS`; ACPI probe installs an ACPI notify handler on `GOOG0003`; platform probe registers on the EC core `event_notifier`.
- Dependencies/config: ACPI optional path, parent `cros_ec_dev`/`cros_ec_device`, host-event helpers, notifier chains.
- Integration role: common fan-out point for PD event consumers elsewhere in the kernel.
- Risks: sends event `0` to preserve behavior when EC pointer is unavailable; ACPI hierarchy assumptions around `GOOG0003` child of `GOOG0004` may defer probe; notifier payload is only the numeric event status.
- Study notes: two separate platform drivers are registered in module init so ACPI and non-ACPI topologies converge on the same notifier chain.

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/Kconfig`
- Purpose: Kconfig menu for Wilco EC support and optional debugfs, event, and telemetry subdrivers.
- Important symbols/config: `WILCO_EC` requires `ACPI && CROS_EC_LPC && LEDS_CLASS && HAS_IOPORT`; optional `WILCO_EC_DEBUGFS`, `WILCO_EC_EVENTS`, `WILCO_EC_TELEMETRY` depend on the core symbol.
- Dependencies/config: core is x86-oriented but `COMPILE_TEST`-enabled; event support implies ACPI event forwarding; telemetry exposes `/dev/wilco_telem0`.
- Integration role: defines build-time composition for the Wilco EC stack.
- Risks: debugfs option explicitly allows raw EC access and is intended only for non-production/debug use.
- Study notes: the help text mirrors the runtime architecture in the source files: core mailbox plus optional ABI-facing children.

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/Makefile`
- Purpose: build wiring for Wilco EC modules.
- Important symbols/config: `wilco_ec.o` aggregates `core.o keyboard_leds.o mailbox.o properties.o sysfs.o`; separate modules are built for `wilco_ec_debugfs`, `wilco_ec_events`, and `wilco_ec_telem`.
- Dependencies/config: object selection matches the Kconfig symbols one-for-one.
- Integration role: shows the core module exports shared helpers while optional ABIs stay in separate loadable units.
- Risks: telemetry module name `wilco_ec_telem` differs from source file `telemetry.o`, so symbol/package naming matters when tracing build outputs.
- Study notes: useful for understanding what functions must be exported across module boundaries.

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/core.c`
- Purpose: core Wilco EC platform driver that claims I/O regions, initializes MEC/LPC access, allocates shared buffers, and creates child platform devices.
- Important symbols: `wilco_ec_probe()` initializes `struct wilco_ec_device`, calls `cros_ec_lpc_mec_init()`, then registers debugfs, RTC, charger, and telemetry child devices plus LED/sysfs support; `wilco_get_resource()` wraps IORESOURCE_IO acquisition.
- Dependencies/config: ACPI platform device `GOOG000C`, MEC LPC helper from `cros_ec_lpc_mec.h`, Wilco mailbox/LED/sysfs helpers, platform child enumeration.
- Integration role: anchor device for all Wilco EC functionality; other Wilco files hang off the `wilco_ec_device` allocated here.
- Risks: child registration/unwind order is manual; `debugfs_pdev` failure is ignored intentionally, unlike others; telemetry child receives a by-value copy of `struct wilco_ec_device` as platform data, which is subtle.
- Study notes: this file defines the subsystem topology more than protocol details; pair it with `mailbox.c` for actual transport.

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/debugfs.c`
- Purpose: debugfs interface for raw Wilco EC mailbox commands plus a few convenience test/status knobs.
- Important symbols: `parse_hex_sentence()` parses free-form hex bytes; `raw_write()` builds a `wilco_ec_message` from first two bytes as message type; `raw_read()` dumps last response as hex; helper commands `h1_gpio` and `test_event` use `CMD_KB_CHROME` subcommands.
- Dependencies/config: debugfs, Wilco mailbox API, EC mailbox size constants.
- Integration role: debug-only escape hatch into low-level mailbox traffic, created by the core driver’s child platform device.
- Risks: global singleton `debug_info` assumes one device; raw interface bypasses higher-level validation and can issue arbitrary commands; response persists only until first read.
- Study notes: the raw file expects a hex sentence, not binary; message type is two bytes big-endian-combined from parsed input.

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/event.c`
- Purpose: exposes Wilco EC ACPI-generated extended events to userspace via `/dev/wilco_eventN` with read/poll semantics and a fixed-size circular queue.
- Important symbols: `ec_event_queue` implements overwrite-on-full buffering; ACPI notify handler executes method `QSET` on event `0x90`, parses packed `struct ec_event` records, and enqueues copies; char-device ops enforce single opener via `atomic_t available`.
- Dependencies/config: ACPI notify handling, cdev/class/IDA, wait queues, userspace copy APIs.
- Integration role: userspace-consumable event ABI for diagnostics/telemetry not represented by normal ACPI objects.
- Risks: queue overflow drops oldest events silently after `kfree(old_event)`; `event_read()` requires buffer at least `EC_ACPI_MAX_EVENT_SIZE`; lifecycle is intricate because device memory survives until all opens close.
- Study notes: the remove path relies on `hangup_device()` and embedded-device refcounting; this is the most complex lifetime management in the Wilco subset.

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/keyboard_leds.c`
- Purpose: Wilco-specific keyboard backlight driver using legacy mailbox messages.
- Important symbols: `wilco_keyboard_leds_msg` is the on-wire request/response; `kbbl_exist()`, `kbbl_init()`, and `set_kbbl()` implement feature detection, initial state, and brightness changes; `wilco_keyboard_leds_init()` registers LED `platform::kbd_backlight`.
- Dependencies/config: Wilco mailbox API and LED subsystem.
- Integration role: initialized directly by the core driver, not as a separate platform child.
- Risks: `brightness_get` is intentionally absent, assuming EC never changes state itself; existence detection treats `response.status != 0xFF` as supported; firmware must already support PWM mode or driver forces default brightness.
- Study notes: the module uses `brightness_set_blocking`, matching the mailbox round-trip nature.

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/mailbox.c`
- Purpose: low-level mailbox protocol implementation for Wilco EC over MEC/LPC I/O.
- Important symbols: `wilco_ec_prepare()` builds `struct wilco_ec_request` and checksum; `wilco_ec_transfer()` writes header/data, triggers command `0xda`, waits for command/status flags to clear, verifies response checksum/result/size, and copies response bytes; exported `wilco_ec_mailbox()` serializes access with `mailbox_lock`.
- Dependencies/config: raw I/O (`inb/outb`), `cros_ec_lpc_io_bytes_mec()`, mailbox struct definitions from platform data headers.
- Integration role: transport primitive used by all higher-level Wilco functions.
- Risks: timeout is `HZ`, so behavior is scheduler-timing-sensitive; response size is rigidly checked against `EC_MAILBOX_DATA_SIZE`; some commands can opt out of response waiting via `WILCO_EC_FLAG_NO_RESPONSE`.
- Study notes: unlike Chrome EC proper, this driver intentionally does not register as a `cros_ec_device` because protocol semantics differ.

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/properties.c`
- Purpose: typed property get/set helpers on top of the Wilco mailbox property message format.
- Important symbols: `ec_property_request/response`; `send_property_msg()` validates echoed op and property ID; exported helpers `wilco_ec_get_property()`, `wilco_ec_set_property()`, and byte-sized wrappers.
- Dependencies/config: Wilco mailbox API, unaligned LE32 helpers, property message definitions from `wilco-ec.h`.
- Integration role: library-like support for other Wilco drivers needing property access.
- Risks: no explicit bound check against `prop_msg->length` before `memcpy()` in set path beyond struct field capacity assumptions; get path trusts EC-provided `rs.length` for copy length.
- Study notes: property IDs are serialized little-endian into a 4-byte array, not host-endian integers on-wire.

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/sysfs.c`
- Purpose: exposes selected Wilco EC controls and informational strings via platform sysfs attributes.
- Important symbols: write-only `boot_on_ac`; read-only `version`, `build_revision`, `build_date`, `model_number`; read-write `usb_charge`; helper `get_info()` issues command `0x38` with sub-op values.
- Dependencies/config: Wilco mailbox API and sysfs helpers.
- Integration role: attached by the core driver to the core device’s kobject, giving stable platform sysfs ABI.
- Risks: several command structs have reserved bytes that must stay zeroed; attribute semantics are simple 0/1 toggles or fixed-width 9-byte strings; failures are mapped mostly to generic `-EIO`.
- Study notes: unlike `properties.c`, this file uses legacy mailbox messages directly for each user-facing knob.

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/telemetry.c`
- Purpose: exposes an allowlisted Wilco EC telemetry command channel through `/dev/wilco_telemN`.
- Important symbols: `check_telem_request()` validates command code, reserved byte, exact/maximum argument size, and special `always1` requirement for battery PPID; session model stores one request/response pair per open fd; single-opener enforced by `atomic_t available`.
- Dependencies/config: cdev/class/IDA, Wilco mailbox API, platform data passed from core child registration.
- Integration role: userspace binary ABI for enterprise/diagnostic telemetry while constraining arbitrary EC access.
- Risks: `read()` returns whatever count userspace requests up to 32 bytes rather than a fixed response length; only one outstanding response per open file; wrong-sized writes return `-EMSGSIZE`/`-EINVAL`.
- Study notes: unlike debugfs raw access, this path always sends a fully zeroed fixed-size request struct after validating that the meaningful prefix is allowlisted.

## `sources/bpf-next/drivers/platform/cznic/Kconfig`
- Purpose: Kconfig menu for CZ.NIC platform drivers, centered on the Turris Omnia MCU and optional feature slices.
- Important symbols/config: `TURRIS_OMNIA_MCU` core depends on I2C and Armada 38x or `COMPILE_TEST`; optional bools enable GPIO, sys-off/wakeup, watchdog, TRNG, and keyctl signing; `TURRIS_SIGNING_KEY` is a hidden helper symbol selected by keyctl support.
- Dependencies/config: feature symbols encode subsystem dependencies (`GPIOLIB`, `RTC_CLASS`, `WATCHDOG`, `KEYS`, `HW_RANDOM`).
- Integration role: compile-time feature matrix reflected directly in the `#ifdef` structure of the source.
- Risks: several optional features default `y`, so enabling the core tends to pull in a broad slice of functionality.
- Study notes: the Kconfig help text closely matches the public ABIs implemented by later files.

## `sources/bpf-next/drivers/platform/cznic/Makefile`
- Purpose: object composition for the Turris Omnia MCU driver and signing-key helper.
- Important symbols/config: `turris-omnia-mcu.o` always includes `...-base.o`; optional objects are added per feature symbol; `turris-signing-key.o` builds independently under `CONFIG_TURRIS_SIGNING_KEY`.
- Dependencies/config: mirrors the Kconfig modularization.
- Integration role: shows that most feature files are linked into one MCU driver rather than loaded as separate modules.
- Risks: helper key type is separate from the MCU core and must be present for keyctl signing support to work.
- Study notes: use this file to reason about which functions in `turris-omnia-mcu.h` need stubbed fallbacks.

## `sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-base.c`
- Purpose: core I2C driver for the Turris Omnia MCU; probes firmware capabilities, exports sysfs metadata, and registers optional subsystems.
- Important symbols: exported `omnia_cmd_write_read()` wraps a 1- or 2-message I2C transfer; `omnia_mcu_read_features()` reads status/features with fallback from 32-bit to 16-bit feature format; `omnia_mcu_read_board_info()` parses serial/MAC/revision; probe chains into sys-off, watchdog, gpio, keyctl, and TRNG registration.
- Dependencies/config: I2C, `linux/turris-omnia-mcu-interface.h`, feature-specific registration functions from the local header, sysfs attribute groups with visibility gating.
- Integration role: central owner of `struct omnia_mcu`; everything else hangs off its populated feature bitmap and cached board metadata.
- Risks: feature discovery has compatibility branches for old firmware, so downstream behavior is firmware-version-sensitive; bootloader-running state only warns; board-info visibility depends on feature bit presence.
- Study notes: the printed firmware hashes and feature-missing notices make this file both probe logic and diagnostics surface.

## `sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-gpio.c`
- Purpose: GPIO and IRQ controller for MCU-backed signals on Turris Omnia, including compatibility logic for old and new MCU interrupt APIs.
- Important symbols: `omnia_gpios[]` is the core GPIO capability table; `omnia_gpio_*` methods implement direction/get/set/multi-set; `omnia_mcu_irq_chip` plus `omnia_irq_*` functions manage nested IRQ delivery; `front_button_mode` sysfs attribute controls MCU-vs-CPU button handling.
- Dependencies/config: gpiolib, IRQ domains, devm helpers, workqueue, MCU interface definitions and feature bits.
- Integration role: exposes dozens of board-specific control/status lines and converts MCU interrupt packets into Linux nested IRQs.
- Risks: behavior diverges sharply by `OMNIA_FEAT_NEW_INT_API`; old firmware requires status-word diffing and emulated button release via delayed work; capability masking is table-driven and easy to misread.
- Study notes: the most important design artifact is the mapping table plus interrupt-byte interleave/deinterleave helpers, which encode the MCU wire protocol.

## `sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-keyctl.c`
- Purpose: integrates MCU-backed ECDSA signing into the Linux keyctl asymmetric key API.
- Important symbols: `omnia_mcu_sign()` sends `OMNIA_CMD_CRYPTO_SIGN_MESSAGE` with a SHA-256 digest and waits for completion signaled by `OMNIA_INT_MESSAGE_SIGNED`; `omnia_msg_signed_irq_handler()` collects the signature; `omnia_signing_key_subtype` defines key metadata and callbacks.
- Dependencies/config: key subsystem, completions, signing-key helper API, MCU IRQ request helper.
- Integration role: feature module layered on top of the generic `.turris-signing-keys` key type from `turris-signing-key.c`.
- Risks: only one signing operation may be active (`sign_requested` guard); interruption during wait returns `-EINTR`; the code assumes the caller passes exactly a SHA-256 digest, not arbitrary message bytes.
- Study notes: public key is read once at registration and later exposed/read through the helper key type.

## `sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-sys-off-wakeup.c`
- Purpose: maps MCU restart/poweroff/wakeup capabilities onto Linux sys-off handlers and RTC alarm semantics.
- Important symbols: `omnia_get_uptime_wakeup()` fetches uptime and wakeup target; RTC ops implement relative-time alarm storage via MCU uptime; `omnia_power_off()` builds a magic/CRC-protected poweroff command; `front_button_poweron` sysfs knob controls whether front button can repower the box after shutdown.
- Dependencies/config: sys_off API, RTC framework, CRC32, reboot mode.
- Integration role: gives the MCU control over board-level reset/power-off behavior and user-visible wake scheduling.
- Risks: RTC is not real wall-clock time, only MCU-uptime-based; poweroff command uses mixed endian handling because CRC unit expects big-endian polynomial input; stored `rtc_alarm` remains in driver state when alarm is disabled.
- Study notes: this is a semantic adapter, not a conventional RTC driver; `RTC_FEATURE_ALARM_WAKEUP_ONLY` documents that explicitly.

## `sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-trng.c`
- Purpose: exposes MCU true random data through the Linux hwrng framework.
- Important symbols: `omnia_trng_read()` waits for `trng_entropy_ready`, reads `OMNIA_CMD_TRNG_COLLECT_ENTROPY`, and returns up to 64 bytes; registration primes the MCU by performing an initial dummy collect.
- Dependencies/config: hwrng subsystem, completions, MCU IRQ helper for `OMNIA_INT_TRNG`.
- Integration role: optional entropy source attached to the MCU core when firmware advertises `OMNIA_FEAT_TRNG`.
- Risks: nonblocking reads return 0 if no completion is pending; IRQ can be lost if someone cleared it and never collected entropy, hence the initial dummy read workaround; reply length byte is trusted up to bounded `min3`.
- Study notes: the init comment explains the firmware/interrupt edge case better than the code structure alone.

## `sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-watchdog.c`
- Purpose: watchdog driver backed by MCU watchdog commands.
- Important symbols: start/stop/ping all map to simple MCU state writes; `omnia_wdt_set_timeout()` writes deciseconds; `omnia_wdt_get_timeleft()` reads and converts back to seconds; module params `timeout` and `nowayout` feed watchdog registration.
- Dependencies/config: watchdog core, MCU command helpers, `linux/units.h` for `DECI`.
- Integration role: optional watchdog registration during MCU probe when firmware supports `OMNIA_FEAT_WDT_PING`.
- Risks: `omnia_wdt_set_timeout()` return value is ignored during initial registration; hardware-running status is inferred from a one-byte read at probe time; conversion truncates deciseconds to whole seconds.
- Study notes: timeout range derives from 16-bit decisecond storage (`65535 / DECI`).

## `sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu.h`
- Purpose: shared private header describing MCU driver state and feature-specific registration hooks.
- Important symbols: `struct omnia_mcu` aggregates board info, GPIO/IRQ state, RTC alarm state, watchdog, TRNG, and keyctl signing data under feature ifdefs; exported registration prototypes with stubbed fallbacks.
- Dependencies/config: many subsystem headers are included because this struct is the feature integration hub.
- Integration role: compile-time contract between `...-base.c` and the optional feature source files.
- Risks: `struct omnia_mcu` layout changes significantly by config, so code must use feature-guarded fields carefully; cached-signature/public-key buffers are security-relevant state in core memory.
- Study notes: reading this header first makes the per-feature files easier to place.

## `sources/bpf-next/drivers/platform/cznic/turris-signing-key.c`
- Purpose: generic helper module implementing a custom Linux key type and keyring for device-backed Turris signing keys.
- Important symbols: `turris_signing_key_type` supplies instantiate/describe/read/asym query/sign ops; `devm_turris_signing_key_create()` creates a key in `.turris-signing-keys`, stores `dev` in payload, and installs a devm cleanup action.
- Dependencies/config: kernel keyring APIs, asymmetric key query/sign hooks, public helper API in `linux/turris-signing-key.h`.
- Integration role: reusable infrastructure consumed by device-specific drivers like the Omnia MCU keyctl module.
- Risks: subtype pointer is stored as the key payload via `rcu_assign_keypointer`; permissions are broad for read/search/view but deny setattr; sign path only supports raw encoding and the subtype-declared hash algorithm.
- Study notes: this file separates generic keyctl plumbing from device-specific crypto transport.

## `sources/bpf-next/drivers/platform/goldfish/Kconfig`
- Purpose: Kconfig entry for Goldfish platform support and the QEMU pipe device.
- Important symbols/config: `GOLDFISH` menu depends on `HAS_IOMEM && HAS_DMA`; `GOLDFISH_PIPE` is the only child option in this subset.
- Dependencies/config: default enable follows `X86_GOLDFISH`.
- Integration role: build gate for the Goldfish virtual pipe driver.
- Risks: help text makes it emulator-specific; enabling outside Goldfish/Android environments is usually pointless.
- Study notes: small menu, but it explains the driver’s intended deployment scope.

## `sources/bpf-next/drivers/platform/goldfish/Makefile`
- Purpose: build file for Goldfish platform drivers.
- Important symbols/config: `obj-$(CONFIG_GOLDFISH_PIPE) += goldfish_pipe.o`.
- Dependencies/config: single-object build tied directly to one symbol.
- Integration role: confirms there is only one runtime component in this subtree.
- Risks: none beyond normal config gating.
- Study notes: useful mostly as build-map context.

## `sources/bpf-next/drivers/platform/goldfish/goldfish_pipe.c`
- Purpose: high-throughput guest/emulator communication driver exposing `/dev/goldfish_pipe` for QEMU/Goldfish services.
- Important symbols: `goldfish_pipe_command` is the shared per-pipe command page; `goldfish_pipe_read_write()` pins user pages, coalesces adjacent physical pages into buffer vectors, issues `PIPE_CMD_READ/WRITE`, and waits on host wakeups for blocking I/O; device-level IRQ path fetches signalled pipe IDs into a shared page and wakes per-pipe wait queues.
- Dependencies/config: miscdevice, platform MMIO/IRQ resources, `pin_user_pages_fast()`, DMA-style physical page exposure, protocol constants from `goldfish_pipe_qemu.h`.
- Integration role: primary ABI between guest userspace and emulator-side pipe services, including open/poll/read/write semantics and shared-memory command transport.
- Risks: host sees guest physical addresses, so correctness depends on page pinning/unpinning discipline; uses `__pa()` on command/shared buffers and assumes page contiguity; pipe IDs index a dynamically resized array under spinlock; blocking behavior relies on emulator signaling correctness.
- Study notes: the architecture splits into per-pipe command pages plus a device-level signalled-pipe buffer; understanding interrupt flow is key to understanding the whole driver.

## `sources/bpf-next/drivers/platform/goldfish/goldfish_pipe_qemu.h`
- Purpose: shared protocol/ABI constants for the Goldfish pipe driver and QEMU.
- Important symbols: `PipePollFlags`, `PipeErrors`, `PipeWakeFlags`, `PipeCloseReason`, `PipeRegs`, `PipeCmdCode`.
- Dependencies/config: included by the driver; comments state values must match the external QEMU header exactly.
- Integration role: hardware/host ABI definition layer for MMIO register layout and command/status semantics.
- Risks: any mismatch with emulator-side constants breaks protocol compatibility; no version negotiation happens here beyond the driver/device version register in the C file.
- Study notes: read this alongside `goldfish_pipe.c` to decode MMIO writes and returned status values.

## `sources/bpf-next/drivers/platform/loongarch/Kconfig`
- Purpose: Kconfig menu for LoongArch platform-specific drivers, currently the generic Loongson laptop driver.
- Important symbols/config: `LOONGARCH_PLATFORM_DEVICES` defaults `y`; `LOONGSON_LAPTOP` depends on `ACPI_EC`, backlight, input, and `MACH_LOONGSON64`, and selects `ACPI_VIDEO` plus `INPUT_SPARSEKMAP`.
- Dependencies/config: tightly tied to ACPI laptop environments.
- Integration role: build gate for the single Loongson laptop driver.
- Risks: default-enabled on LoongArch may pull in the driver unexpectedly on broad configs.
- Study notes: selected symbols foreshadow the implementation: ACPI hotkeys + vendor backlight.

## `sources/bpf-next/drivers/platform/loongarch/Makefile`
- Purpose: build rule for the Loongson laptop driver.
- Important symbols/config: `obj-$(CONFIG_LOONGSON_LAPTOP) += loongson-laptop.o`.
- Dependencies/config: one-symbol, one-object mapping.
- Integration role: trivial build glue.
- Risks: none.
- Study notes: mainly confirms subtree simplicity.

## `sources/bpf-next/drivers/platform/loongarch/loongson-laptop.c`
- Purpose: ACPI-based generic Loongson laptop/all-in-one driver handling hotkeys, lid switch events, and vendor backlight control.
- Important symbols: `acpi_evalf()` is a local ACPI method wrapper; `hotkey_map()` loads keymap package `KMAP` into `sparse_keymap`; `event_notify()` decodes ACPI event type/scancode pairs; backlight helpers wrap ACPI methods `ECBG`, `ECBS`, `ECLL`, `ECSL`, `\BLSW`; init registers a platform hotkey driver plus a platform backlight device if firmware methods exist.
- Dependencies/config: ACPI notify handling, sparse-keymap/input, ACPI video backlight policy, backlight subsystem.
- Integration role: top-level laptop support driver, using one “subdriver” abstraction for hotkeys and vendor backlight coordination.
- Risks: ACPI method names and package formats are firmware-specific and weakly validated; `backlight_device_register()` return value is ignored; notify setup tolerates missing devices by partially continuing; several globals (`generic_inputdev`, `hotkey_handle`, `bl_powered`) imply single-device assumptions.
- Study notes: the code is organized around generic helpers and one current subdriver; the event model splits event type from scan code using masks/shifts.

## `sources/bpf-next/drivers/platform/mellanox/Kconfig`
- Purpose: Kconfig menu for multiple Mellanox/Nvidia platform drivers.
- Important symbols/config: defines build options for `MLX_PLATFORM`, `MLXREG_DPU`, `MLXREG_HOTPLUG`, `MLXREG_IO`, `MLXREG_LC`, `MLXBF_TMFIFO`, `MLXBF_BOOTCTL`, `MLXBF_PMC`, and `NVSW_SN2201`.
- Dependencies/config: options span ACPI, I2C, PCI, HWMON, NET, VIRTIO, ARM64/x86/ARM, with `REGMAP`/`REGMAP_I2C` selections where needed.
- Integration role: top-level configuration map for the Mellanox platform subtree represented here only by build metadata.
- Risks: none in code flow, but symbol names and dependency mix indicate a heterogeneous subtree with separate hardware families.
- Study notes: since no implementation files are shown here, this file is the main source of scope and feature taxonomy.

## `sources/bpf-next/drivers/platform/mellanox/Makefile`
- Purpose: build map for Mellanox/Nvidia platform drivers.
- Important symbols/config: one `obj-$(CONFIG_...) += ...` line per driver module, including `mlx-platform.o`, `mlxbf-*`, `mlxreg-*`, and `nvsw-sn2201.o`.
- Dependencies/config: mirrors the Kconfig symbols directly.
- Integration role: confirms the subtree is modular and split across many independent platform drivers.
- Risks: none directly; naming helps locate module outputs when tracing config-to-binary mapping.
- Study notes: useful only as build inventory in this prompt subset.
