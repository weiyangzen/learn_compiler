## `sources/bpf-next/drivers/hid/hid-logitech-dj.c`

- Purpose: multiplexes one Logitech receiver into multiple logical child `hid_device`s, one per paired keyboard/mouse/etc., and routes DJ/HID++ traffic between the physical receiver and those children.
- Important symbols:
  - `enum recvr_type` selects receiver families (`dj`, `hidpp`, `27mhz`, `bluetooth`, Lightspeed variants).
  - `struct dj_receiver_dev` is the shared per-receiver state across multiple USB interfaces: child device table, `kfifo` of pairing work, mode flags, lock, work item.
  - `struct dj_device` is the synthetic child HID device with `reports_supported` bitmask and `device_index`.
  - Descriptor blobs (`kbd_descriptor`, `mse_*`, `hidpp_descriptor`, etc.) are concatenated in `logi_dj_ll_parse()` to synthesize a report descriptor per paired device.
  - `logi_dj_ll_driver` implements the child device low-level transport; `raw_request` rewrites HID++ or LED traffic back to the receiver.
- Dependencies/configuration:
  - Depends on HID core APIs (`hid_allocate_device`, `hid_add_device`, `hid_input_report`, `hid_hw_raw_request`), USB interface numbering, `kfifo`, workqueues, and `hid-ids.h` product IDs.
  - `MAX_RDESC_SIZE`, `NUMBER_OF_HID_REPORTS`, and `hid_reportid_size_map` define descriptor/report ABI assumptions for synthesized children.
- Integration role:
  - `logi_dj_probe()` parses the receiver, filters extra KVM interfaces, groups multiple physical interfaces into one `dj_receiver_dev`, starts hardware IO, switches the receiver into DJ/HID++ notification mode, then queries paired devices.
  - `logi_dj_raw_event()` demuxes incoming packets into DJ notifications, HID++ notifications, or forwarded input reports.
  - Paired/unpaired events are deferred through `notif_fifo` and `delayedwork_callback()` so child device creation/destruction happens outside atomic context.
  - Child devices are assigned `HID_GROUP_LOGITECH_DJ_DEVICE` or `HID_GROUP_LOGITECH_27MHZ_DEVICE`, which lets `hid-logitech-hidpp.c` bind to them later.
- Risks:
  - Concurrency is subtle: receiver state is shared across interfaces, with mixed mutex/spinlock/kref lifetime rules.
  - `kfifo_in()` return values are ignored in queue helpers, so notification loss under pressure is possible.
  - Several paths assume report sizes and report IDs are exact; malformed firmware/KVM behavior falls back to warnings or re-query logic.
  - 27 MHz devices have security caveats surfaced only as warnings; pairing replacement is inferred heuristically from device IDs.
- Study notes:
  - The core pattern is “physical receiver driver creates synthetic children, HID++ driver handles those children.”
  - `WORKITEM_TYPE_UNKNOWN` is the recovery path for missed pairing notifications; it re-queries the receiver and re-enables DJ mode if needed.
  - Bluetooth/Dinovo special handling mostly exists to map built-in touchpads and multi-interface path matching correctly.

## `sources/bpf-next/drivers/hid/hid-logitech-hidpp.c`

- Purpose: implements Logitech HID++ transport and device features for both receiver-routed devices and direct USB/Bluetooth HID++ devices, covering naming, battery, hi-res scrolling, touchpads, special mouse/keyboards, and force feedback.
- Important symbols:
  - `struct hidpp_device` is the central runtime object: synchronous request state (`send_mutex`, waitqueue, answer buffer), quirks/capabilities, battery state, delayed work, and optional subclass private data.
  - `struct hidpp_report` abstracts both RAP/HID++ 1.0 (`rap`) and FAP/HID++ 2.0 (`fap`) packets.
  - Quirk flags (`HIDPP_QUIRK_*`) drive behavior for device classes (`WTP`, `M560`, `K400`, `G920`) and feature toggles (consumer keys, extra mouse buttons, hi-res scroll, delayed init, etc.).
  - `hidpp_send_message_sync()`, `hidpp_send_fap_command_sync()`, and `hidpp_send_rap_command_sync()` are the core transport helpers.
- Dependencies/configuration:
  - Heavy use of HID core, input subsystem, power supply subsystem, USB wireless status, workqueues, waitqueues, and fixed-point trig for force feedback.
  - Supports three report sizes (`0x10`, `0x11`, `0x12`); `hidpp_validate_device()` verifies descriptor-advertised lengths before enabling HID++ handling.
  - Module param `disable_tap_to_click` affects K400 behavior.
- Integration role:
  - Binds to synthetic DJ children (`HID_GROUP_LOGITECH_DJ_DEVICE` / `27MHZ`) and selected direct USB/Bluetooth devices.
  - `hidpp_probe()` first starts HID without input/hidraw, fetches stable name/serial via HID++, then connects hid-input/hidraw so userspace sees corrected metadata.
  - `hidpp_connect_event()` performs deferred “device is really online now” initialization: subclass setup, battery probing, hi-res scroll detection, optional delayed input creation.
  - `hidpp_raw_event()` handles synchronous command replies, connect/disconnect events, battery notifications, wheel/button/vendor-key side channels, then subclass raw handlers (`wtp_raw_event`, `m560_raw_event`).
- Major feature areas visible here:
  - Battery support spans HID++ 1.0 register reads and several HID++ 2.0 features (`0x1000`, `0x1001`, `0x1004`, `0x1f20`, solar keyboard).
  - Hi-res scrolling supports HID++ 1.0 fast scroll and HID++ 2.0 wheel/scroll features, with `hidpp_scroll_counter` converting hi-res units into legacy wheel events.
  - Touchpad support (`wtp_*`) converts raw HID++ multitouch frames into MT slot events.
  - G920/G923 force feedback uses HID++ feature `0x8123`, a dedicated single-threaded workqueue, and input FF hooks.
- Risks:
  - Return conventions are tricky: positive values are protocol errors, negative values are transport/kernel errors.
  - Large feature surface means many special cases; behavior is driven by device tables plus dynamic feature detection.
  - Force-feedback commands are queued asynchronously; queue growth is only warned about, not bounded.
  - Battery initialization picks one active battery model path; mixed/partial feature support could be brittle.
  - Some parsing uses direct casts/packed layouts and fixed byte offsets, so ABI drift in device firmware would be hard to tolerate.
- Study notes:
  - The file is organized by HID++ feature page and device class; reading it top-down as transport helpers -> feature pages -> subclasses -> generic glue is the easiest path.
  - `hidpp_report_fixup()` and delayed `hid_connect()` are key to understanding how this driver corrects descriptors and exported metadata before userspace sees the device.
  - For receiver-backed devices, this file is downstream of `hid-logitech-dj.c`; for direct USB/Bluetooth devices, it is the primary functional driver.

## `sources/bpf-next/drivers/hid/hid-macally.c`

- Purpose: tiny quirk driver for the Macally `ikey` keyboard with a broken HID report descriptor.
- Important symbols:
  - `macally_report_fixup()` checks exact descriptor bytes/size and changes both logical and usage maximum from `0x65` to `0x67`.
  - `macally_id_table` matches `USB_VENDOR_ID_SOLID_YEAR` + `USB_DEVICE_ID_MACALLY_IKEY_KEYBOARD`.
- Dependencies/configuration:
  - Only depends on HID core/module plumbing and `hid-ids.h`.
  - No custom probe/remove/input logic; behavior is entirely descriptor fixup.
- Integration role:
  - Lets generic HID parsing accept keys above the device’s incorrectly advertised maximums, specifically power and equals keys per the comment.
- Risks:
  - Fixup is byte-offset based and assumes one exact descriptor layout.
  - No fallback validation beyond size and two byte checks.
- Study notes:
  - This is a standard “descriptor patch only” HID quirk driver: minimal surface, no runtime protocol.

## `sources/bpf-next/drivers/hid/hid-magicmouse.c`

- Purpose: adds multitouch, button emulation, scroll-wheel emulation, and battery handling for Apple Magic Mouse / Magic Trackpad variants over Bluetooth and USB.
- Important symbols:
  - Module params control behavior: `emulate_3button`, `emulate_scroll_wheel`, `scroll_speed`, `scroll_acceleration`, `report_undeciphered`.
  - `struct magicmouse_sc` tracks multitouch state, per-touch scroll state, work for multitouch-enable retry, and a battery polling timer.
  - `magicmouse_emit_touch()` decodes product-specific touch frame layouts and emits MT slot events; for mice it also derives emulated scroll wheel events.
  - `magicmouse_emit_buttons()` uses touch position/size heuristics to emulate middle/right button behavior.
- Dependencies/configuration:
  - Depends on HID raw events, input multitouch APIs, delayed work, timers, and optional `CONFIG_HID_BATTERY_STRENGTH`.
  - Uses product/version-specific constants for geometry, resolutions, report IDs, and feature reports that enable multitouch mode.
- Integration role:
  - `magicmouse_probe()` parses the HID device, starts hardware, optionally schedules USB battery polling, registers synthetic input reports, and sends feature reports to switch the device into multitouch mode.
  - `magicmouse_raw_event()` handles all custom touch report parsing and suppresses/defaults HID input handling as needed.
  - `magicmouse_report_fixup()` rewrites the USB battery descriptor for Magic Mouse 2 / Trackpad 2 so it looks like a mouse collection instead of vendor-defined usage.
- Risks:
  - Parsing is highly device-specific, using many fixed offsets and report-size formulas.
  - Scroll/button emulation is heuristic and user-tunable; behavior can vary with touch size/placement and timing.
  - Multitouch enabling is explicitly hacky for some devices (`-EIO` treated as quasi-success, delayed retry path).
  - Battery polling exists only for certain USB models and depends on separate HID battery infrastructure.
- Study notes:
  - The driver primarily replaces default hid-input behavior with raw packet parsing.
  - Mouse vs trackpad vs Trackpad 2 formats differ materially; most logic branches on `input->id.product`.
  - The recursive `DOUBLE_REPORT_ID` handling is specific to older trackpads sending two reports in one packet.

## `sources/bpf-next/drivers/hid/hid-maltron.c`

- Purpose: replaces the Maltron L90 keyboard’s broken HID descriptor with a corrected static descriptor so media keys become valid.
- Important symbols:
  - `maltron_rdesc_o` is the known-bad original descriptor.
  - `maltron_rdesc` is the patched replacement; the key change is in the consumer control section, where logical min/max are widened to match the advertised usage range.
  - `maltron_report_fixup()` compares the entire incoming descriptor against `maltron_rdesc_o` and returns the replacement on exact match.
- Dependencies/configuration:
  - Depends only on HID core/module plumbing and `hid-ids.h`.
  - No runtime protocol logic; descriptor substitution only.
- Integration role:
  - Ensures hid-input accepts the keyboard’s media key reports by correcting descriptor semantics before parsing.
- Risks:
  - Exact-byte matching means firmware revisions with a slightly different broken descriptor would bypass the fix.
  - Returning a static replacement descriptor couples behavior tightly to this one known device layout.
- Study notes:
  - Another pure descriptor-quirk driver, but more conservative than `hid-macally.c` because it matches and replaces the full descriptor rather than patching a few bytes in place.
