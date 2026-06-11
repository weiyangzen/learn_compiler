## `sources/bpf-next/drivers/hid/hid-appletb-kbd.c`
- Purpose: Apple Touch Bar mode driver for MacBook Pro Touch Bar devices; switches Touch Bar between `ESC`, `FN`, `SPCL`, and `OFF`, remaps F-keys to media/brightness actions, and manages backlight dim/off on inactivity.
- Important symbols/config: module params `mode`, `fntoggle`, `autodim`, `dim_timeout`, `idle_timeout`; `struct appletb_kbd` holds HID mode field, input handles, backlight device, timer state; sysfs `mode` attribute exposes runtime mode changes.
- Dependencies: HID core (`hid_parse`, `hid_hw_start/open`, `hid_set_field`, `hid_hw_request`), input subsystem with `sparse_keymap`, backlight subsystem via named device `"appletb_backlight"`, separate Apple backlight driver via `MODULE_SOFTDEP("pre: hid_appletb_bl")`.
- Integration role: `probe` locates the output field `HID_USAGE_MODE`, registers an `input_handler` to watch the internal Apple keyboard/trackpad, intercepts Touch Bar HID key events in `appletb_kbd_hid_event`, and temporarily toggles SPCL/FN mode on `KEY_FN`.
- Risks/study notes: relies on product-string matching `"Internal Keyboard"` for companion device detection; backlight lookup failure is non-fatal but changes behavior; `saved_mode/current_mode` interactions across suspend and Fn-toggle are worth tracing if mode restoration bugs appear.

## `sources/bpf-next/drivers/hid/hid-asus.c`
- Purpose: Large vendor HID driver for assorted Asus keyboards, touchpads, batteries, Fn-lock, keyboard backlight, descriptor fixups, and several model-specific raw-event quirks.
- Important symbols/config: `struct asus_drvdata` is central state; quirk bits (`QUIRK_*`) drive nearly every path; touchpad geometry comes from `struct asus_touchpad_info`; report IDs like `FEATURE_KBD_REPORT_ID`, `INPUT_REPORT_ID`, and battery report `0x03` are device protocol anchors.
- Dependencies: HID/input/MT/power-supply/LED subsystems, USB and DMI helpers, Asus WMI hooks (`asus_wmi_evaluate_method`, `asus_hid_event`, listener registration) declared outside this file, and hid-core callbacks `report_fixup`, `input_mapping`, `input_configured`, `raw_event`, `resume/reset_resume`.
- Integration role: `probe` sets quirks from the ID table and runtime detection, optionally enables `HID_QUIRK_MULTI_INPUT`, parses descriptors, starts HW, runs Asus handshake/init reports, registers backlight/battery helpers, and names/configures input devices; raw events are used for multitouch parsing, battery notifications, fan-key WMI forwarding, and filtering spurious packets.
- Risks/study notes: many behaviors depend on exact report bytes and DMI/interface-number checks, so regressions are likely from descriptor/protocol drift; several init paths intentionally warn instead of failing, which preserves basic input but can mask partial feature loss; trace `asus_report_fixup`, `asus_probe`, and `asus_raw_event` together when studying a specific device family.

## `sources/bpf-next/drivers/hid/hid-aureal.c`
- Purpose: Minimal descriptor-fixup driver for Aureal Cy se W-01RN USB devices.
- Important symbols/config: only `aureal_report_fixup`; it patches a logical maximum byte from `0x01` to `0x65` when the descriptor matches the known broken layout.
- Dependencies: HID core generic probe/start path via `module_hid_driver`; no custom input/event handling.
- Integration role: binds by USB VID/PID and supplies a fixed report descriptor so generic HID parsing can succeed/use the intended limits.
- Risks/study notes: pure byte-offset fixup is fragile if firmware changes descriptor layout; no validation beyond size and two bytes.

## `sources/bpf-next/drivers/hid/hid-axff.c`
- Purpose: Adds rumble force-feedback support for ACRUX game controllers while leaving baseline HID input handling to hid-core.
- Important symbols/config: `CONFIG_HID_ACRUX_FF` gates FF support; `struct axff_device` stores the output report; `axff_play` scales strong/weak magnitudes to 8-bit values and alternates them across report fields.
- Dependencies: HID output reports, input memless FF (`input_ff_create_memless`), hid-core start/open/close helpers.
- Integration role: `ax_probe` parses and starts the device without generic FF, attempts `axff_init`, then immediately `hid_hw_open`s because the device otherwise “goes into a coma”; failure to enable FF is downgraded to a warning.
- Risks/study notes: assumes first output report layout is usable for rumble and uses field-count heuristics; special-case product `0xf705` bypasses the “at least 4 fields” check, so protocol differences there deserve attention.

## `sources/bpf-next/drivers/hid/hid-belkin.c`
- Purpose: Small quirk driver for Belkin/Labtec devices, mainly forcing `hiddev` on one KVM device and remapping a few wireless-keyboard consumer usages.
- Important symbols/config: local quirk bits `BELKIN_HIDDEV` and `BELKIN_WKBD`; `belkin_input_mapping` maps usages `0x03a`..`0x03c` to `KEY_SOUND`, `KEY_CAMERA`, `KEY_DOCUMENTS`.
- Dependencies: HID core generic parse/start; optional `HID_CONNECT_HIDDEV_FORCE`.
- Integration role: `probe` stores `driver_data` as drvdata, parses, and starts with an adjusted connect mask; input mapping only activates for consumer-page usages on the Labtec keyboard entry.
- Risks/study notes: drvdata is just an integer cast through a pointer, so this file assumes no structured per-device state is needed; otherwise straightforward.

## `sources/bpf-next/drivers/hid/hid-betopff.c`
- Purpose: Adds simple rumble support for Betop-based controllers using the first HID output report.
- Important symbols/config: `struct betopff_device`; `hid_betopff_play` writes left/right motor strengths into `report->field[2]` and `[3]`; `betop_probe` optionally sets `HID_QUIRK_MULTI_INPUT` from `id->driver_data`.
- Dependencies: input memless FF, HID output-report transport, generic hid-core parse/start.
- Integration role: after parse/start (without generic FF), `betopff_init` validates the output report, zeros all values, registers `FF_RUMBLE`, and sends an initial report.
- Risks/study notes: `betop_probe` ignores the return value from `betopff_init`, so FF setup failure does not surface; hard-coded use of fields 2/3 means descriptor compatibility is critical.

## `sources/bpf-next/drivers/hid/hid-bigbenff.c`
- Purpose: Replaces a broken gamepad descriptor and adds both rumble and four LED endpoints for a BigBen PS3-compatible pad.
- Important symbols/config: fixed descriptor `pid0902_rdesc_fixed`; `struct bigben_device` tracks LED bitmask, rumble state, removal state, and a single worker; output report uses byte 0 as message type (`0x01` LED, `0x02` rumble).
- Dependencies: HID report fixup and output-report helpers, input memless FF, LED classdev registration, workqueue/spinlock coordination.
- Integration role: `probe` parses/starts without generic FF, validates an 8-byte output report, registers FF and four LED class devices, seeds default state (`LED1` on), and schedules worker to push both LED and FF state.
- Risks/study notes: worker reuses one shared output report buffer/state for two message types, so serialized workqueue behavior is important; descriptor replacement is all-or-nothing by exact original size.

## `sources/bpf-next/drivers/hid/hid-cherry.c`
- Purpose: Fixes Cherry Cymotion report descriptors and remaps three consumer usages to programmable key events.
- Important symbols/config: `ch_report_fixup` patches bytes at offsets 11/12 and 16/17 to change invalid usage values; `ch_input_mapping` maps consumer usages `0x301`..`0x303` to `KEY_PROG1`..`KEY_PROG3`.
- Dependencies: HID core generic handling through `report_fixup` and `input_mapping`.
- Integration role: very thin specialization layer for two Cherry device IDs.
- Risks/study notes: like other offset-based fixups, safe only for the exact known descriptors.

## `sources/bpf-next/drivers/hid/hid-chicony.c`
- Purpose: Handles Chicony vendor usages, a wireless-radio control report that should emit `KEY_RFKILL`, and an Acer Switch 12 descriptor overflow bug.
- Important symbols/config: `CH_WIRELESS_CTL_REPORT_ID` is treated specially in `ch_report_wireless`; `ch_input_mapping` maps Microsoft-vendor usages to buttons and brightness/WLAN/camera keys; `ch_switch12_report_fixup` clamps usage/logical maxima from `0x7fff` to `0x2fff`.
- Dependencies: USB-only probe path, `HID_QUIRK_INPUT_PER_APP`, hid-core `raw_event` and `input_mapping`.
- Integration role: `probe` forces per-application input splitting, parses, and starts; `raw_event` converts a vendor wireless-control report into a synthetic RFKill key press/release pair.
- Risks/study notes: report fixup applies only on interface 1 for one product; raw-event path assumes `report->field[0]->hidinput->input` exists, so malformed descriptor changes could break the synthetic event path.

## `sources/bpf-next/drivers/hid/hid-cmedia.c`
- Purpose: Two CMedia-specific drivers in one file: one for CM6533 audio-jack insert/remove switch events, and one descriptor-fixup-only driver for HS-100B mute-button hardware.
- Important symbols/config: raw-event signatures `ji_in`, `ji_out`, `ji_sfx` detect headphone plug state from 16-byte packets; `struct cmhid` stores the forced HID input device; `hs100b_rdesc_fixed` corrects the HS-100B descriptor so microphone mute has a real usage.
- Dependencies: HID raw-event and input-configured hooks, switch input events (`EV_SW` / `SW_HEADPHONE_INSERT`), explicit driver registration/unregistration instead of `module_hid_driver`.
- Integration role: `cmhid_probe` forces HID input and hiddev, suppresses normal input mapping (`return -1`), then reports jack insertion/removal manually from raw packets; the second driver only supplies `report_fixup`.
- Risks/study notes: CM6533 logic is entirely signature-based and ignores all other reports; battery-style dual-driver module init/exit means failure ordering matters, but the code handles rollback for the second registration.

## `sources/bpf-next/drivers/hid/hid-core.c`
- Purpose: Core HID bus and parser implementation: report-descriptor scanning/parsing, report/field allocation, event dispatch, bus matching/probing, raw requests, sysfs exposure, and driver registration.
- Important symbols/config: module param `ignore_special_drivers`; parser helpers (`fetch_item`, `hid_parser_global/local/main`, `hid_scan_report`, `hid_open_report`); report/event helpers (`hid_register_report`, `hid_set_field`, `hid_find_field`, `hid_input_report`, `hid_report_raw_event`); bus lifecycle (`hid_add_device`, `hid_connect`, `hid_hw_start/open/close`, `__hid_register_driver`).
- Dependencies: input, hidraw, hiddev, debug, power-management hooks, BPF integration points (`dispatch_hid_bpf_*`, `call_hid_bpf_rdesc_fixup`, `hid_bpf_*`), plus lower-level transport `ll_driver` callbacks.
- Integration role: every device flows through this file: bus driver parses original descriptor, group scanning chooses special-vs-generic matching, matched driver may fix up and reopen the descriptor, then input/raw/hidraw/hiddev listeners and driver callbacks process reports.
- Risks/study notes: this file mixes permissive scan-time parsing with stricter open-time parsing; driver callbacks can short-circuit raw/input processing via return codes; report ordering and resolution-multiplier logic are nontrivial and worth tracing when debugging unexpected event order or axis scaling.

## `sources/bpf-next/drivers/hid/hid-corsair-void.c`
- Purpose: HID driver for Corsair Void wired/wireless headsets, exposing battery, firmware, microphone-up state, wireless connection status, alert triggering, and sidetone controls.
- Important symbols/config: request/report IDs `0xC9`, `0xCA`, `0xFF`, status report `0x64`, firmware report `0x66`; `struct corsair_void_drvdata` tracks battery, mic, connection, firmware, delayed refresh work, and deferred battery add/remove/update flags; sysfs attrs include `fw_version_*`, `microphone_up`, `send_alert`, `set_sidetone`, `sidetone_max`.
- Dependencies: HID raw requests, USB control transfers for wired sidetone, power-supply subsystem, workqueues/delayed work, USB wireless status notification helpers.
- Integration role: `probe` parses, creates sysfs, starts HID, and schedules delayed status/firmware refreshes; `raw_event` decodes incoming receiver packets, updates cached state, and adds/removes a power-supply instance on wireless headset connect/disconnect.
- Risks/study notes: packet semantics are partially reverse-engineered in comments; battery registration is asynchronous and state-change driven, so teardown ordering matters; wireless/headset presence and firmware state are intentionally reset on disconnect, which is a key behavior to remember when reading sysfs.

## `sources/bpf-next/drivers/hid/hid-corsair.c`
- Purpose: Mixed Corsair driver covering K90/K70-class keyboard extras and report-fixup for certain Corsair mice.
- Important symbols/config: quirk bits `CORSAIR_USE_K90_MACRO` and `_BACKLIGHT`; configurable module-param key maps for G-keys, record keys, and profile keys; K90 USB vendor requests like `K90_REQUEST_BRIGHTNESS`, `K90_REQUEST_MACRO_MODE`, `K90_REQUEST_STATUS`, `K90_REQUEST_PROFILE`.
- Dependencies: HID core plus USB control transfers and LED class devices; macros and sysfs only apply on interface 0; mouse fixup depends on exact broken descriptor offsets for GLAIVE/Scimitar.
- Integration role: `probe` parses/starts, then optionally registers K90 record/backlight LEDs and sysfs attributes for macro mode/current profile; `input_mapping` translates vendor keyboard usages to Linux keycodes; `event` mirrors macro-record start/stop into the record LED cache.
- Risks/study notes: keyboard extras use manual allocations/unregistrations instead of devm; `event` only updates cached LED brightness, actual device sync happens through work items or sysfs-triggered changes; mouse report fixup is independent of the keyboard feature path.

## `sources/bpf-next/drivers/hid/hid-cougar.c`
- Purpose: Supports Cougar 500K/700K keyboards by translating a vendor HID interface’s special-key packets into normal key events, sharing state between multiple HID interfaces on the same USB device.
- Important symbols/config: module param `g6_is_space` dynamically changes mapping of G6 between `KEY_SPACE` and `KEY_F18`; `cougar_mapping` defines vendor-code to keycode translation; `struct cougar_shared` carries the shared keyboard `input_dev` and enable state across sibling interfaces.
- Dependencies: HID report fixup, raw-event interception, shared-device matching via `hid_compare_device_paths`, devm action cleanup, and standard hid-core open/start helpers.
- Integration role: keyboard interface exposes the real `input_dev`; special vendor interface is opened with `HID_CONNECT_HIDRAW`, receives raw packets, and injects translated `EV_KEY` events into the shared keyboard input device.
- Risks/study notes: shared-interface discovery depends on matching physical paths and list bookkeeping under a mutex; `raw_event` always returns `-EPERM` for the vendor interface to block further handling, so mapping completeness directly affects visible key behavior.
