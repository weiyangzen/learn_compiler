## `sources/bpf-next/drivers/hid/usbhid/hid-pidff.c`
Purpose: USB HID PID force-feedback implementation that translates Linux `ff_effect` operations into HID PID report traffic. It discovers report/field layout from the device descriptor, uploads/updates/plays/erases effects, manages device gain/autocenter, and exposes callbacks through `input_ff_create()`.

Important symbols/configuration: `struct pidff_device` is the core runtime state, caching HID reports, field/value bindings, effect bookkeeping, special fields, and quirk flags. The `pidff_reports[]` / `pidff_set_*[]` tables map HID PID usages to array indexes. Key flow is `hid_pidff_init_with_quirks()` -> report discovery (`pidff_find_reports`, `pidff_init_fields`) -> FF callback wiring (`pidff_upload_effect`, `pidff_erase_effect`, `pidff_playback`, `pidff_set_gain`, `pidff_set_autocenter`). Quirks from `hid-pidff.h` alter descriptor expectations and upload behavior.

Dependencies/integration: Depends on HID core report structures (`hid_report`, `hid_field`), input FF API (`struct ff_effect`, `input_ff_create`), and synchronous HID request helpers (`hid_hw_request`, `hid_hw_wait`, `hid_device_io_start/stop`). This file is the bridge between generic Linux FF semantics and low-level PID report descriptors.

Risks: Behavior is descriptor-driven and tolerant of many malformed devices via quirk auto-detection; that keeps more hardware working but makes correctness depend on fragile usage matching. `pidff_set_effect_direction()` currently hardwires `direction_enable = 1`, so the multi-axis path is effectively dead code. Upload/playback sequencing relies on repeated polling and magic retry counts; failures surface as `-EIO`/`-EREMOTEIO` after loops rather than precise diagnostics. Several paths assume report fields exist once init succeeds, so descriptor drift is a major compatibility risk.

Study notes: Follow the upload path in order: effect type resolution -> `pidff_request_effect_upload()` -> `PIDFF_SET_REPORT_IF_NEEDED`/`PIDFF_SET_ENVELOPE_IF_NEEDED` -> playback via `pidff_playback_pid()`. Also note the two descriptor parsing layers: generic usage/value binding in `pidff_find_fields()` and “special field” extraction in `pidff_find_special_fields()`.

## `sources/bpf-next/drivers/hid/usbhid/hid-pidff.h`
Purpose: public header for the USB HID PID force-feedback helper, mainly defining quirk bits and init entry points.

Important symbols/configuration: `HID_PIDFF_QUIRK_*` flags describe tolerated descriptor omissions (`MISSING_DELAY`, `MISSING_PBO`, `MISSING_NEG_*`, `MISSING_DEADBAND`) and behavior overrides (`PERMISSIVE_CONTROL`, `FIX_CONDITIONAL_DIRECTION`, `PERIODIC_SINE_ONLY`). `hid_pidff_init()` and `hid_pidff_init_with_quirks()` are exported only when `CONFIG_HID_PID` is enabled; otherwise they are `NULL` macros.

Dependencies/integration: Included by PID-capable USB HID drivers that want to enable force feedback. It depends only on `<linux/hid.h>` and the HID config symbol.

Risks: The `NULL` macro fallback requires callers to treat these as optional hooks correctly; misuse could become a compile/runtime hazard outside the intended pattern. Quirk bits encode compatibility policy, so adding new ones changes ABI-like behavior between low-level drivers and this helper.

Study notes: Use this file as the quirk vocabulary reference when reading `hid-pidff.c`; almost every optional path in that implementation is keyed off these defines.

## `sources/bpf-next/drivers/hid/usbhid/hiddev.c`
Purpose: character-device interface for raw HID access over USB HID, exposing event streaming plus a broad ioctl surface for reports, fields, usages, collections, and device metadata.

Important symbols/configuration: `struct hiddev_list` is the per-open file state with a ring buffer, flags, async notification, and a thread mutex. Core paths are open/close (`hiddev_open`, `hiddev_release`), event injection (`hiddev_hid_event`, `hiddev_report_event`, `hiddev_send_event`), buffered reads (`hiddev_read`), polling, and the large ioctl dispatcher (`hiddev_ioctl`, plus `hiddev_ioctl_usage` and `hiddev_ioctl_string`). Minor allocation uses `CONFIG_USB_DYNAMIC_MINORS`.

Dependencies/integration: Sits on top of `struct hid_device`, USB interface lookup via `usbhid_find_interface()`, HID report tables, and USB registration (`usb_register_dev`). It integrates with HID core by receiving interrupt/report events and with userspace through `/dev/usb/hiddev*`.

Risks: The event ring overwrites old data when full by advancing `head` without explicit overflow accounting, so heavy traffic can silently lose events. The ioctl surface is broad and security-sensitive; it carefully uses `array_index_nospec()` in several paths, but correctness still depends on report descriptor consistency and user-provided indexes. Lifetime handling is subtle: `hiddev_disconnect()` may leave objects alive until the last fd closes, so open-count and `existancelock` discipline matters.

Study notes: Read `hiddev_lookup_report()` and `hiddev_lookup_usage()` first; most ioctl behavior reduces to those helpers. Then inspect `hiddev_ioctl_usage()` for the actual policy split between direct report-id addressing and exhaustive usage lookup.

## `sources/bpf-next/drivers/hid/usbhid/usbhid.h`
Purpose: internal USB HID header defining the `usbhid_device` transport state and a small API shared by USB HID drivers.

Important symbols/configuration: `usbhid_init_reports()` and `usbhid_find_interface()` are the visible helpers. `struct usbhid_device` holds USB interface metadata, input/control/output URBs and DMA buffers, software FIFOs, retry/reset state, and I/O flags. The bit index constants (`HID_CTRL_RUNNING`, `HID_OPENED`, `HID_IN_POLLING`, etc.) define the transport state machine.

Dependencies/integration: This is the shared transport-facing layer between HID core and USB-specific drivers like `hiddev.c`. It depends on USB, HID FIFO types, timers, workqueues, waitqueues, and input infrastructure.

Risks: The `iofl` flags are numeric bit positions, not masks, so callers must consistently use bitops. Because this header exposes transport internals, changes here can ripple widely across USB HID driver code. The `hid_to_usb_dev()` macro assumes the device-parent layout used by HID-over-USB.

Study notes: Treat this file as the map for USB HID runtime state rather than behavior; the real control/data path logic lives elsewhere, but this struct explains what state those paths mutate.

## `sources/bpf-next/drivers/hid/usbhid/usbkbd.c`
Purpose: simple USB HID Boot Protocol keyboard driver that bypasses generic HID parsing and reports keyboard input/LED state through the input subsystem.

Important symbols/configuration: `usb_kbd_keycode[256]` maps boot scancodes to Linux keycodes. `struct usb_kbd` stores IRQ/LED URBs, old/new 8-byte boot reports, LED state, DMA buffers, and naming strings. `usb_kbd_irq()` decodes modifier bits and 6-key rollover slots, `usb_kbd_event()`/`usb_kbd_led()` manage LED output, and probe/open/close wire the input device and URBs.

Dependencies/integration: Uses the USB input path (`usb_fill_int_urb`, `usb_fill_control_urb`), input core (`input_report_key`, `input_sync`), and HID only for logging/macros. It binds specifically to boot-protocol keyboard interfaces via `USB_INTERFACE_INFO(..., BOOT, KEYBOARD)`.

Risks: Memory allocation cleanup is coarse: `usb_kbd_alloc_mem()` can fail after partial allocation, and `usb_kbd_free_mem()` assumes all members are valid, so safety depends on allocator/free helpers tolerating `NULL`. Input decoding is fixed to the 8-byte boot format and does not handle richer HID keyboards. LED updates are serialized with a spinlock and URB resubmission state, but repeated rapid LED changes may collapse intermediate states by design.

Study notes: This is a compact example of a boot-protocol driver: probe validates a single interrupt-IN endpoint, IRQ handler compares `old` vs `new` reports for releases/presses, and LED output uses a class control request (`0x09`, value `0x200`).

## `sources/bpf-next/drivers/hid/usbhid/usbmouse.c`
Purpose: minimal USB HID Boot Protocol mouse driver that decodes a fixed boot mouse packet into Linux input button and relative-motion events.

Important symbols/configuration: `struct usb_mouse` holds device strings, input device, interrupt URB, and an 8-byte coherent data buffer. `usb_mouse_irq()` interprets `data[0]` button bits plus `REL_X`, `REL_Y`, and `REL_WHEEL` from bytes 1..3. Probe validates a single interrupt-IN endpoint, allocates the buffer/URB, sets input capability bits, and registers the device.

Dependencies/integration: Uses USB input helpers, coherent DMA, and the input subsystem. Matching is boot-protocol mouse only via `USB_INTERFACE_INFO(..., BOOT, MOUSE)`.

Risks: Like `usbkbd.c`, this is rigidly tied to the boot packet layout and ignores extended HID mouse features. Error unwinding is manual and easy to regress; current labels rely on USB free helpers and `input_free_device()` to tolerate partially initialized state. The handler resubmits on most errors, so persistent transport faults may spam logs.

Study notes: This file is the mouse analogue of `usbkbd.c`; compare their probe/open/IRQ patterns to see the common boot-driver template.

## `sources/bpf-next/drivers/hid/wacom.h`
Purpose: shared Wacom driver header defining core device/container structures, worker types, LED/battery/remote state, and helper declarations used across the Wacom HID driver.

Important symbols/configuration: `struct wacom` is the top-level per-device state, embedding `struct wacom_wac`, work items, timer, LED state, battery state, optional remote state, and transport handles. Supporting structs model LEDs (`wacom_led`, `wacom_group_leds`), batteries, and remotes. Inline helpers include `wacom_schedule_work()`, `wacom_s32tou()`, and `wacom_rescale()`.

Dependencies/integration: Pulls in HID, USB input, LEDs, power supply, kfifo, timers, and a not-shown `wacom_wac` definition from companion headers. This header is the central interface between system code (`wacom_sys.c`) and Wacom protocol logic elsewhere.

Risks: `struct wacom` is large and cross-cutting; many subsystems share it, so lifetime and locking mistakes can cascade. `wacom_s32tou()` intentionally bypasses normal signed HID interpretation, which is necessary for some broken descriptors but easy to misuse. The header exposes many externs, so compile-time coupling is high.

Study notes: Read this before `wacom_sys.c`; it tells you which concerns exist in the driver at all: pen/touch/pad inputs, remote pairing, LED control, battery reporting, and deferred workers.

## `sources/bpf-next/drivers/hid/wacom_sys.c`
Purpose: Wacom HID system-side driver logic: HID report I/O wrappers, descriptor parsing/quirks, device mode switching, input-device allocation/registration, LED/sysfs/battery/remote management, wireless reconfiguration, and driver probe/remove/resume hooks.

Important symbols/configuration: Key setup flow is `wacom_probe()` -> `hid_parse()` -> `wacom_parse_and_register()`. HID parsing uses `wacom_feature_mapping()`, `wacom_usage_mapping()`, `wacom_parse_hid()`, and `wacom_retrieve_hid_descriptor()` to populate `wacom_features` and patch broken descriptors. Runtime/device-mode control lives in `_wacom_query_tablet_data()`, `wacom_set_device_mode()`, and Bluetooth-specific `wacom_bt_query_tablet_data()`. Shared multi-interface state is managed through `wacom_hdev_data`, `wacom_add_shared_data()`, and sibling heuristics. Peripheral subsystems include LED control (`wacom_led_control`, sysfs attrs, LED classdev registration), batteries, remotes, and deferred workers (`wireless_work`, `remote_work`, `mode_change_work`).

Dependencies/integration: Deeply integrated with HID core (`hid_parse`, `hid_hw_start/stop/open/close`, raw report requests, raw events), input core, sysfs/devres, LED and power_supply frameworks, USB device topology for sibling/wireless handling, and Wacom protocol helpers declared in `wacom.h`/`wacom_wac.h`.

Risks: This file has dense lifecycle complexity: resources are grouped with devres but also manually released/rebuilt during wireless reconnects and mode changes. Sibling detection is heuristic, especially for `HID_GENERIC`, so cross-interface pairing can fail on unusual topologies. Raw-event pen-serial enforcement intentionally queues and replays events; ordering bugs there would affect proximity/tool identification. Several sysfs/control paths send HID feature/output reports and assume device-specific semantics, so vendor quirks are a major maintenance surface.

Study notes: For orientation, separate the file into four themes: descriptor parsing/quirks, registration/lifecycle, LED+battery+remote plumbing, and worker-driven reconfiguration. The most important control path is `wacom_parse_and_register()`, since most helpers exist to feed or support that one routine.
