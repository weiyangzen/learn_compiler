## `sources/bpf-next/drivers/hid/hid-input.c`
- Purpose: generic HID core bridge from parsed HID reports/usages to Linux input events, plus helper paths for LEDs, batteries, resolution multipliers, key remapping, and report-driven event dispatch.
- Important symbols: `hid_keyboard[]` and `hid_hat_to_axis[]` hardcode common usage translations; `hidinput_calc_abs_res()` is exported and computes ABS resolution from HID logical/physical units; `hidinput_configure_usage()` is the main mapping switch; `hidinput_hid_event()` is the main runtime event translator; `hidinput_connect()/disconnect()/reset_resume()` manage per-device input registration and resume-time reprogramming.
- Configuration/hooks: honors many HID core/driver hooks and quirks, notably `driver->input_mapping`, `input_mapped`, `feature_mapping`, `input_configured`, plus quirks like duplicate-usage incrementing, bad-pad axis fixup, X/Y invert, no input sync, skip output reports, and multi-input/per-application splitting.
- Dependencies: HID core report/field/usage structures, Linux input subsystem, optional `CONFIG_HID_BATTERY_STRENGTH` power-supply registration/querying, workqueue-based LED output, and exported helpers used by other HID drivers.
- Integration role: this is the subsystem’s default mapper; most vendor drivers in this directory either rely on it entirely or override small pieces via callbacks and descriptor fixups.
- Risks: mapping is table/switch heavy and sensitive to HID usage constants; duplicate usages are dropped unless a quirk is set; battery support depends on device-specific quirk tables and raw-report behavior; several paths depend on report descriptor sanity (`report_count`, units, min/max, slot tagging).
- Study notes: the stylus/tool-state logic around `HID_DG_ERASER`, `INVERT`, `INRANGE`, `TIPSWITCH`, and `TIPPRESSURE` is a distinct state machine; `hidinput_change_resolution_multipliers()` actively rewrites feature reports; KUnit coverage is conditionally included via `hid-input-test.c`.

## `sources/bpf-next/drivers/hid/hid-ite.c`
- Purpose: narrow quirk driver for specific ITE keyboard-controller based devices, mainly Acer detachable docks and an ITE8595 rfkill button case.
- Important symbols: `QUIRK_TOUCHPAD_ON_OFF_REPORT`; `ite_report_fixup()` patches specific descriptor bytes from `0x81 0x02` to `HID_MAIN_ITEM_RELATIVE`; `ite_input_mapping()` remaps vendor page `0x00880078/79` to `KEY_F22/F23`; `ite_event()` synthesizes `KEY_RFKILL` press/release on reports that always carry value `0`.
- Dependencies: HID core parsing/startup, generic `hidinput` mapping infrastructure, Linux input event helpers, and IDs from `hid-ids.h`.
- Integration role: sits above generic `hid-input.c`, fixing descriptors before parse and intercepting only a few usages/events while leaving normal HID mapping untouched.
- Risks: descriptor patching uses fixed report sizes and byte offsets, so firmware variants can bypass or break the fix; vendor-page usage constants are hardcoded and undocumented here.

## `sources/bpf-next/drivers/hid/hid-jabra.c`
- Purpose: minimal Jabra USB HID filter that suppresses vendor-defined usages while allowing standard usages to use generic mapping.
- Important symbols: `HID_UP_VENDOR_DEFINED_MIN/MAX`; `jabra_input_mapping()` logs each usage and returns `-1` for vendor-defined pages, `0` otherwise.
- Dependencies: HID input-mapping callback path and generic HID input conversion.
- Integration role: prevents noisy or meaningless vendor usages from surfacing as generic buttons/axes while preserving standard headset controls.
- Risks: all vendor-defined pages are dropped wholesale, so legitimate device-specific controls would be invisible unless a richer mapping is added later.
- Study notes: this file is intentionally small; the behavior is almost entirely delegated to `hid-input.c`.

## `sources/bpf-next/drivers/hid/hid-kensington.c`
- Purpose: custom mapping for Kensington Slimblade Trackball vendor usages.
- Important symbols: `ks_input_mapping()` watches `HID_UP_MSVENDOR` and maps usage `0x01` to `BTN_MIDDLE`, `0x02` to `BTN_SIDE`.
- Dependencies: HID input mapping callback and generic HID/input code.
- Integration role: overrides two otherwise vendor-specific controls so the trackball exposes normal Linux button semantics.
- Risks: only two usages are handled; unknown vendor usages fall back to generic handling, which may still ignore them or map them poorly depending on descriptor shape.

## `sources/bpf-next/drivers/hid/hid-keytouch.c`
- Purpose: replaces a broken report descriptor for a specific Keytouch IEC keyboard with a baked-in standard keyboard descriptor.
- Important symbols: `keytouch_fixed_rdesc[]` is the replacement descriptor; `keytouch_report_fixup()` always logs and substitutes it, updating `*rsize`.
- Dependencies: HID report-fixup hook and generic HID keyboard parsing afterward.
- Integration role: makes an otherwise non-compliant device parsable by the normal HID/input stack.
- Risks: total descriptor replacement assumes the device matches this exact layout; any hidden reports or non-keyboard features in the original descriptor are discarded.

## `sources/bpf-next/drivers/hid/hid-kye.c`
- Purpose: large quirk/fixup driver for many Kye/Genius devices, especially tablets with broken descriptors and a few mice/keyboards with malformed consumer or button reports.
- Important symbols: many static replacement descriptors (`*_control_rdesc`, `kye_tablet_rdesc`, `kye_tablet_mouse_rdesc`); `kye_tablets_info[]` parameterizes tablet logical/physical extents, units, mouse presence, and optional control report; `kye_consumer_control_fixup()` clamps bad usage maxima; `kye_tablet_fixup()` rebuilds tablet descriptors from the parameter table; `kye_tablet_enable()` sends feature report ID 5 magic values to switch tablets into absolute mode.
- Dependencies: HID report-fixup path, feature report access, unaligned helpers, and normal HID startup/open.
- Integration role: converts several non-compliant devices into usable generic HID tablets/mice/keyboards by rebuilding descriptors and, for tablets, sending an enable sequence after startup.
- Risks: descriptor surgery is offset-based and tightly coupled to the baked templates; `kye_tablet_enable()` depends on undocumented magic feature values; adding new tablet IDs requires a correct `kye_tablet_info` entry or probe-time failure/logging occurs.
- Study notes: this file is effectively a small descriptor database; the `TODO` comment shows remaining unsupported battery/sleep behavior for some tablet models.

## `sources/bpf-next/drivers/hid/hid-kysona.c`
- Purpose: HID driver for Kysona/VXE mice that exposes battery/charging status through the power-supply subsystem by polling proprietary reports.
- Important symbols: `struct kysona_drvdata` stores online/battery state and delayed work; `kysona_online_request[]` and `kysona_battery_request[]` are fixed outbound report payloads; `kysona_battery_probe()` registers a battery and starts periodic polling; `kysona_raw_event()` decodes returned reports into `online`, `battery_capacity`, `battery_charging`, and `battery_voltage`.
- Dependencies: USB-only HID devices, power-supply subsystem, raw HID output reports, delayed work.
- Integration role: augments otherwise generic mouse handling with battery telemetry on interface `1`; normal HID input still comes from `hid_hw_start(HID_CONNECT_DEFAULT)`.
- Risks: protocol is fully magic-byte based; polling is periodic rather than event-driven; `kysona_probe()` logs `ret` from the wrong variable on battery-probe failure; only exact packet sizes/IDs are accepted.
- Study notes: status is updated asynchronously via `raw_event`; sysfs battery reads only reflect the last polled response.

## `sources/bpf-next/drivers/hid/hid-lcpower.c`
- Purpose: remaps Logitech-vendor-page usages from an LC Power remote to standard media/colored-key input codes.
- Important symbols: `ts_input_mapping()` matches `HID_UP_LOGIVENDOR` and maps a small fixed set of usages to `KEY_YELLOW/GREEN/BLUE/RED`, `KEY_HOME`, `KEY_TV`, `KEY_VCR`, and `KEY_MENU`.
- Dependencies: HID input-mapping callback and generic HID input layer.
- Integration role: translates remote-control vendor usages into usable Linux keycodes while leaving the rest to generic HID handling.
- Risks: mapping coverage is intentionally narrow; formatting suggests legacy copy/paste ancestry, so future edits should be checked carefully for style and fallthrough mistakes.

## `sources/bpf-next/drivers/hid/hid-led.c`
- Purpose: generic multi-device USB RGB LED driver that exposes supported HID LED gadgets as Linux LED class devices.
- Important symbols: `enum hidled_type/report_type`; per-device `hidled_config` table; transport helpers `hidled_send()`/`hidled_recv()`; device-specific init/write paths for Riso Kagaku, Dream Cheeky, ThingM, Delcom, and Luxafor; `hidled_probe()` selects config by `id->driver_data`, initializes the device, starts HIDRAW-only access, then registers RGB LED class devices.
- Dependencies: HID core raw/output reports, `hidraw`, LED subsystem including multichannel naming conventions, per-device protocol packets, mutex for report serialization.
- Integration role: bypasses normal input semantics and treats selected HID devices as LED controllers exposed under `/sys/class/leds`.
- Risks: protocol support is hand-coded and device-specific; `thingm_init()` mutates `ldev->config` based on firmware response; Delcom probing depends on shared VID/PID family-code disambiguation; I/O uses fixed report sizes and may fail silently on firmware variation.
- Study notes: each RGB group is represented as three separate `led_classdev`s, not a multicolor classdev.

## `sources/bpf-next/drivers/hid/hid-lenovo-go-s.c`
- Purpose: configuration-side HID driver for Lenovo Legion Go S devices, exposing MCU/gamepad/touchpad/RGB settings through sysfs and a multicolor LED class device.
- Important symbols: global static `drvdata` (`struct hid_gos_cfg`); 64-byte `command_report`/`version_report`; `hid_gos_raw_event()` decodes incoming configuration-interface packets; `mcu_property_out()` serializes output reports and waits on `send_cmd_complete`; many sysfs helpers/macros generate attribute handlers; `gos_cdev_rgb` plus RGB sysfs group expose joystick-ring lighting.
- Dependencies: USB endpoint discrimination (`GO_S_CFG_INTF_IN`), HID raw/output report channel, completions, delayed work, multicolor LED subsystem, sysfs groups.
- Integration role: only the configuration interface is handled specially; other interfaces are started as generic HID devices. The driver builds a user-facing control plane on top of proprietary MCU commands.
- Risks: `drvdata` is file-global, so the implementation is effectively single-device; `mcu_property_out()` ignores timeout/error results after waiting and always returns `0`; several setters send zero-length payloads when value `0` is chosen, which is protocol-specific and fragile; endpoint detection assumes `cur_altsetting->endpoint` indexing is enough.
- Study notes: startup queries are deferred because immediate probe-time commands reportedly lock the MCU; RGB profile indexing uses `drvdata.rgb_profile + 2`, so profile numbering is protocol-coupled.

## `sources/bpf-next/drivers/hid/hid-lenovo-go.c`
- Purpose: broader Legion Go series configuration driver for the original/Go2 gamepads, exposing controller, dongle, MCU, touchpad, calibration, DPI, OS-mode, and RGB controls through sysfs plus an RGB multicolor LED device.
- Important symbols: global static `drvdata` (`struct hid_go_cfg`); `command_report` with explicit `report_id/id/cmd/sub_cmd/device_type`; `hid_go_raw_event()` intercepts only packets from endpoint `0x83` and forwards all others back into `hid_input_report()`; `mcu_property_out()` is the synchronous output-report transport; large macro set generates sysfs files for left/right handles, MCU, dongle, touchpad, and RGB; `cfg_setup()` preloads version info via delayed work.
- Dependencies: HID core with `HID_QUIRK_INPUT_PER_APP | HID_QUIRK_MULTI_INPUT`, USB endpoint routing, completions, sysfs, multicolor LEDs, raw/output reports.
- Integration role: mixes generic HID input with a proprietary control/configuration channel; non-config reports are re-injected into HID input processing so normal input keeps working.
- Risks: same single-global-`drvdata` limitation as `hid-lenovo-go-s.c`; `mcu_property_out()` also discards timeout/error state after waiting and returns `0`; some sysfs attribute definitions appear inconsistent with intent, e.g. `imu_enabled_right` uses `FEATURE_IMU_BYPASS`, `reset_tx_dongle` is declared read-only despite “reset” naming, and `reset_right` targets `LEFT_CONTROLLER`; RGB speed inversion is described as normalization but stored/displayed asymmetrically.
- Study notes: this file is primarily a proprietary command protocol wrapper; the calibration sysfs paths are write-only triggers plus separate status reads, and the endpoint-based split is key to understanding why generic input still works.
