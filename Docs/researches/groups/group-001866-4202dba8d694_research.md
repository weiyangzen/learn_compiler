## `sources/bpf-next/drivers/hid/hid-roccat.c`
- Purpose: shared Roccat char-device transport for “special events” that cannot be reconstructed from plain HID input; exposes one device per HID instance with per-reader cursors over a shared circular buffer.
- Key pieces: `struct roccat_device`, `struct roccat_reader`, `roccat_read/poll/open/release/ioctl`, exported `roccat_report_event()`, `roccat_connect()`, `roccat_disconnect()`, `ROCCAT_CBUF_SIZE`, `ROCCATIOCGREPSIZE`.
- Dependencies/integration: built on `cdev`, wait queues, mutexes, HID power/open/close helpers, and `linux/hid-roccat.h`; intended as an auxiliary ABI that other Roccat HID drivers call via the exported symbols.
- Risks/study notes: `roccat_report_event()` is documented as interrupt-context but takes mutexes, which is a major context-safety concern; it also dereferences `devices[minor]` without local locking/null checks. Reads can truncate reports and discard the remainder, and slow readers intentionally lose old events when the ring wraps.

## `sources/bpf-next/drivers/hid/hid-saitek.c`
- Purpose: quirk driver for specific Saitek/Mad Catz devices, fixing a broken PS1000 descriptor and normalizing “mode” button behavior on R.A.T./M.M.O. mice.
- Key pieces: `struct saitek_sc { quirks, mode; }`, quirk bits `SAITEK_FIX_PS1000`, `SAITEK_RELEASE_MODE_RAT7`, `SAITEK_RELEASE_MODE_MMO7`, plus `saitek_report_fixup()`, `saitek_raw_event()`, `saitek_event()`.
- Dependencies/integration: standard HID probe path (`hid_parse`, `hid_hw_start`), device matching from `hid-ids.h`; `raw_event` edits incoming packets before generic HID/input handling, and `event` synthesizes an immediate release for the remapped mode button.
- Risks/study notes: behavior depends on exact descriptor sizes/byte offsets and exact raw packet lengths (`7`/`8`), so it is revision-fragile. The `mode` state machine is simple and worth tracing together with the `usage->code - BTN_MOUSE` checks.

## `sources/bpf-next/drivers/hid/hid-samsung.c`
- Purpose: collection of Samsung-specific HID fixes: IR remote descriptor repair plus custom input remapping for several keyboards, gamepads, action mouse, and universal keyboard variants.
- Key pieces: `samsung_irda_report_fixup()`, multiple `*_input_mapping()` helpers, dispatcher `samsung_input_mapping()`, and `samsung_probe()` logic that forces `HIDDEV` for one 184-byte IR descriptor variant.
- Dependencies/integration: mixes USB- and Bluetooth-matched IDs from `hid-ids.h`; uses HID input mapping hooks to override consumer/keyboard/button usages with Linux keycodes and BT trigger-happy codes.
- Risks/study notes: heavily hardcoded descriptor signatures and usage IDs; some mappings use raw numeric keycodes (`0x2bd`, `0x2f5` etc.) rather than named constants, which is ABI-relevant but harder to audit. The near-duplicated keyboard vs universal-keyboard mapping paths are the main reading hotspot.

## `sources/bpf-next/drivers/hid/hid-semitek.c`
- Purpose: one-off report-descriptor fix for a Semitek keyboard interface where report ID `0x04` is described as an array instead of a bitmask.
- Key pieces: single `semitek_report_fixup()` that patches `rdesc[0x84]` from `0x00` to `0x02` after matching a specific descriptor signature.
- Dependencies/integration: minimal HID quirk driver matched by one USB ID; relies entirely on hid-core after descriptor repair.
- Risks/study notes: exact-size/exact-offset match (`0xcb`, `0x83`, `0x84`) makes this intentionally narrow and easy to break on firmware revisions.

## `sources/bpf-next/drivers/hid/hid-sensor-custom.c`
- Purpose: generic/custom HID sensor consumer that exposes sensor fields as dynamic sysfs attributes and streams input samples to userspace via a misc device; also redirects some recognized sensors into specially named platform devices.
- Key pieces: `struct hid_sensor_custom`, `struct hid_sensor_custom_field`, sample header `struct hid_sensor_sample`, enable path via `enable_sensor`, dynamic attribute creation in `hid_sensor_custom_add_attributes()`, misc FIFO path (`hid_sensor_capture_sample`, `hid_sensor_custom_read`), and known-sensor matching/registration helpers.
- Dependencies/integration: sits on top of `hid-sensor-hub` exported APIs, `platform_device`, `miscdevice`, `kfifo`, `sysfs`, and `DMI`; binds platform IDs `HID-SENSOR-2000e1` and `HID-SENSOR-2000e2`, which are created by the sensor-hub core.
- Risks/study notes: only a single misc reader is allowed (`misc_opened` bit), and samples are dropped when FIFO space is insufficient. Dynamic sysfs naming/parsing is string-based and fragile, and `hid_sensor_custom_add_field()` frees `sensor_inst->fields` on `krealloc` failure without clearing the pointer, which is worth checking in cleanup/error paths.

## `sources/bpf-next/drivers/hid/hid-sensor-hub.c`
- Purpose: core HID sensor hub driver that parses hub collections, spawns child MFD devices per physical/application collection, routes raw reports to registered callbacks, and exports feature/input access helpers for sensor clients.
- Key pieces: `struct sensor_hub_data`, callback registry `struct hid_sensor_hub_callbacks_list`, exported APIs `sensor_hub_register_callback/remove_callback`, `sensor_hub_set_feature/get_feature`, `sensor_hub_input_attr_get_raw_value`, `sensor_hub_input_get_attribute_info`, `sensor_hub_device_open/close`, and `sensor_hub_raw_event()`.
- Dependencies/integration: depends on hid-core collection/report model, `mfd_add_hotplug_devices()`, and `linux/hid-sensor-hub.h`; creates child platform devices named `HID-SENSOR-%x` with `hid_sensor_hub_device` platform data.
- Risks/study notes: callback lookup and raw-event dispatch run under spinlocks, so callback implementations must avoid sleeping; suspend/resume callback walks do the same. `sensor_hub_raw_event()` only emits `send_event` once after the field loop using the last matched callback/collection, and sync reads rely on pending state plus raw-event completion rather than direct report parsing.

## `sources/bpf-next/drivers/hid/hid-sigmamicro.c`
- Purpose: descriptor repair for a SiGma Micro keyboard family by recognizing one full descriptor image and patching one byte.
- Key pieces: static canonical descriptor `sm_0059_rdesc[]` and `sm_report_fixup()` which `memcmp()`s the full descriptor and changes `rdesc[99]` to `0x02`.
- Dependencies/integration: narrow HID quirk driver for one USB ID; otherwise hands off to generic HID/input processing.
- Risks/study notes: full-descriptor equality means even minor firmware drift disables the fix. The fixed byte sits inside the keyboard report block, so reviewing the canned descriptor is the key to understanding what semantic change is intended.

## `sources/bpf-next/drivers/hid/hid-sjoy.c`
- Purpose: SmartJoy/Super Joy adapter support, mainly optional force-feedback initialization for PS2-to-USB adapters.
- Key pieces: under `CONFIG_SMARTJOYPLUS_FF`, `struct sjoyff_device`, memless FF callback `hid_sjoyff_play()`, `sjoyff_init()`, and probe-time quirk setup from `driver_data`.
- Dependencies/integration: uses HID output reports plus `input_ff_create_memless`; probe applies HID quirks such as `HID_QUIRK_MULTI_INPUT`, `HID_QUIRK_NOGET`, and `HID_QUIRK_SKIP_OUTPUT_REPORTS`.
- Risks/study notes: FF setup assumes output report ordering/counts rather than named reports. `sjoyff_init()` return value is ignored in `sjoy_probe()`, so FF failures do not fail device bring-up.

## `sources/bpf-next/drivers/hid/hid-sony.c`
- Purpose: large multi-device Sony-family driver covering Sixaxis/Navigation/Move, PS3 BD remotes, Buzz controllers, touchpad remotes, and multiple instrument/dongle families, with custom mapping, descriptor replacement, LEDs, battery, FF, sensors, touchpad nodes, and transport-specific init.
- Key pieces: quirk bitmask definitions; massive `struct sony_sc`; hardcoded descriptors `motion_rdesc` and `ps3remote_rdesc`; mapping helpers (`sixaxis_mapping`, `navigation_mapping`, `ps3remote_mapping`, instrument/guitar/turntable mappings); transport/output helpers (`sixaxis_set_operational_*`, `*_send_output_report`); raw parsers (`sixaxis_parse_report`, `nsg_mrxu_parse_report`, `rb4_*_parse_report`); global duplicate-suppression via MAC list and `ida`.
- Dependencies/integration: integrates HID, input, multitouch, LEDs, power_supply, USB control URBs/timers, workqueues, and suspend/resume; `input_configured` is where most per-device ABI setup happens after hid-core created the input node.
- Risks/study notes: this file is highly protocol-specific and offset-driven; many behaviors hinge on packet size/report ID exact matches and on device-name-based quirk augmentation. The most important study path is `sony_probe()` → `sony_input_configured()` → `sony_raw_event()` plus the per-quirk output-report path.

## `sources/bpf-next/drivers/hid/hid-speedlink.c`
- Purpose: fix a Speedlink mouse that exposes a keyboard LED interface and emits bad relative motion values causing cursor jumps.
- Key pieces: `speedlink_input_mapping()` drops `HID_UP_LED` usages, `speedlink_event()` filters X/Y relative events via `usage_table`, rejecting `abs(value) >= 256` and `value == 0`.
- Dependencies/integration: relies on `usage_table` to intercept only relative X/Y usages; otherwise generic HID handling remains in place.
- Risks/study notes: the filter is intentionally blunt and may discard large legitimate deltas if firmware behavior changes. This is a compact example of using `usage_table` to scope an `event` hook narrowly.

## `sources/bpf-next/drivers/hid/hid-steam.c`
- Purpose: Valve Steam Controller / Steam Deck driver that manages native gamepad input, haptics, Deck sensors, battery, wireless connect state, and “lizard mode” mouse/keyboard emulation, while preserving hidraw users via a layered virtual HID device.
- Key pieces: `struct steam_device`; feature-report transport helpers `steam_send_report()/steam_recv_report()/steam_write_settings()`; lizard-mode control `steam_set_lizard_mode()`; registration/unregistration of input, sensor, and battery devices; virtual hidraw layer via `steam_client_ll_driver`; raw decoders for `ID_CONTROLLER_STATE`, `ID_CONTROLLER_WIRELESS`, `ID_CONTROLLER_STATUS`, and `ID_CONTROLLER_DECK_STATE`.
- Dependencies/integration: combines HID, input, FF, workqueues, RCU, power_supply, and a second synthetic `hid_device`; only interfaces with feature reports are treated as the “real” Valve interface, while emulated mouse/keyboard interfaces are left to hid-core.
- Risks/study notes: protocol handling is almost entirely undocumented constant/offset logic, so the large inline packet comments are the primary ABI map. The most non-obvious behavior is the interaction between `client_opened`, lizard mode, and temporary unregistration of the kernel input devices to avoid duplicate input with hidraw clients.

## `sources/bpf-next/drivers/hid/hid-steelseries.c`
- Purpose: two unrelated SteelSeries paths in one file: SRW-S1 wheel descriptor/LED support, and Arctis headset battery polling/status tracking.
- Key pieces: `struct steelseries_device` for headset state, optional `struct steelseries_srws1_data` for LEDs, fixed descriptor `steelseries_srws1_rdesc_fixed`, SRW-S1 LED setters, headset battery requests (`arctis_1_battery_request`, `arctis_9_battery_request`), delayed polling, and `steelseries_headset_raw_event()`.
- Dependencies/integration: uses HID raw requests, LEDs, power_supply, delayed work, and USB wireless status updates; probe special-cases SRW-S1, otherwise opens the HID device immediately to support periodic battery exchanges.
- Risks/study notes: battery parsing is model-specific and keyed to fixed response shapes; if a response is missing, the code re-queues another poll after `STEELSERIES_HEADSET_BATTERY_TIMEOUT_MS`. The Arctis 9 gate on `steelseries_is_vendor_usage_page()` and the direct `hdev->rdesc` signature checks are intentionally brittle.

## `sources/bpf-next/drivers/hid/hid-sunplus.c`
- Purpose: small Sunplus desktop quirk driver that fixes a broken report descriptor range and remaps two consumer usages to zoom keys.
- Key pieces: `sp_report_fixup()` patches descriptor bytes at offsets `104-111`, and `sp_input_mapping()` maps consumer usages `0x2003`/`0x2103` to `KEY_ZOOMIN`/`KEY_ZOOMOUT`.
- Dependencies/integration: standard HID fixup plus input-mapping hook for a single matched USB device.
- Risks/study notes: descriptor repair is offset/signature-based and narrow. The usage IDs are vendor/device-specific enough that this is best read as a targeted compatibility shim, not a general Sunplus policy.
