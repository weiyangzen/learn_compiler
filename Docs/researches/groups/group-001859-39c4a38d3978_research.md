## `sources/bpf-next/drivers/hid/hid-ft260.c`
Purpose: HID transport driver for FTDI FT260 USB HID-to-I2C bridge, exposing an `i2c_adapter` plus sysfs controls for bridge state and clocking.

- Important symbols/config: `FT260_RD_DATA_MAX`/`FT260_WR_DATA_MAX` cap transfer chunking; `FT260_WAKEUP_NEEDED_AFTER_MS` drives periodic wake/status reads; packed report structs mirror device feature/output/input report ABI; `struct ft260_device` holds HID handle, I2C adapter, completion, buffers, and cached clock.
- Dependencies: HID core (`hid_hw_raw_request`, `hid_hw_output_report`, power hints), I2C core (`i2c_adapter`, SMBus ops), USB interface inspection, sysfs attributes.
- Integration role: `ft260_probe()` verifies USB/HID access, checks interface mode, initializes adapter quirks/algo, and registers sysfs group. `ft260_raw_event()` assembles incoming read reports into `read_buf` and completes blocked readers. `ft260_i2c_xfer()`/`ft260_smbus_xfer()` serialize all transfers behind `dev->lock`.
- Risks: multi-part read path depends on correct report sizing and completion timing; many error paths collapse to `-EIO`, hiding device-specific status; sysfs store macros accept raw values with little semantic validation; combined-write-read is intentionally limited to first message length `<= 2`.
- Study notes: this is a good example of HID used as a transport for another bus. Read `ft260_xfer_status()`, `ft260_hid_output_report_check_status()`, and `ft260_i2c_read()` together to understand wakeup, polling, and async input-report completion.

## `sources/bpf-next/drivers/hid/hid-gaff.c`
Purpose: optional force-feedback support for GreenAsia PID `0x0012` game controllers.

- Important symbols/config: built only when `CONFIG_GREENASIA_FF`; `struct gaff_device` stores the chosen HID output report; `hid_gaff_play()` maps Linux rumble magnitudes into two motor bytes and emits two output reports.
- Dependencies: HID output report list inspection, input FF memless API, device IDs from `hid-ids.h`.
- Integration role: `ga_probe()` parses HID, starts hardware without generic FF, then `gaff_init()` finds the first input device and first output report and registers `FF_RUMBLE`.
- Risks: initialization ignores `gaff_init()` failure in `ga_probe()`; assumes output report layout/field count is stable and the first output report is the rumble one; no explicit remove/cleanup path beyond dev lifetime.
- Study notes: minimal pattern for bolting memless FF onto an otherwise standard HID gamepad.

## `sources/bpf-next/drivers/hid/hid-gembird.c`
Purpose: report-descriptor fixup for a Gembird joypad whose HID descriptor mislabels axes.

- Important symbols/config: `gembird_jpd_faulty_rdesc` and `gembird_jpd_fixed_rdesc` describe the faulty segment and replacement; `GEMBIRD_START_FAULTY_RDESC` pins the offset where the patch is expected.
- Dependencies: HID `report_fixup`, device-managed allocation, `memcmp`/`memcpy`.
- Integration role: `gembird_report_fixup()` detects the exact broken descriptor fragment, allocates a larger descriptor, preserves prefix data, substitutes the fixed fragment, and updates `*rsize`.
- Risks: fixup is offset- and byte-pattern-specific; near-matching firmware variants will bypass the patch.
- Study notes: shows the common HID driver pattern of surgical descriptor replacement instead of custom event handling.

## `sources/bpf-next/drivers/hid/hid-generic.c`
Purpose: fallback generic HID driver used when no more specific HID driver should claim a device.

- Important symbols/config: `hid_generic_match()` enforces fallback rules using quirks and a scan across all HID drivers; `hid_generic_probe()` sets `HID_QUIRK_INPUT_PER_APP`.
- Dependencies: HID bus driver iteration (`bus_for_each_drv`), HID quirks, standard parse/start helpers.
- Integration role: catches `HID_BUS_ANY/HID_GROUP_ANY/HID_ANY_ID` devices after special-driver filtering, then exposes them through normal HID input plumbing.
- Risks: correctness depends on special drivers advertising proper match tables/quirks; overly broad generic binding would otherwise steal devices.
- Study notes: `__check_hid_generic()` and `hid_generic_match()` are the main policy logic; the rest is intentionally tiny.

## `sources/bpf-next/drivers/hid/hid-gfrm.c`
Purpose: Google Fiber remote driver handling special key remaps and synthetic Search-key events.

- Important symbols/config: driver distinguishes `GFRM100` vs `GFRM200` via `driver_data`; `GFRM100_SEARCH_KEY_REPORT_ID`/state bytes define a vendor report converted into standard consumer search usage.
- Dependencies: HID input mapping, raw event reinjection via `hid_report_raw_event`, input soft-repeat.
- Integration role: `gfrm_probe()` registers a missing input report ID for GFRM100 so those packets reach `gfrm_raw_event()`. `gfrm_input_mapping()` remaps a couple of consumer usages. `gfrm_input_configured()` enables software autorepeat.
- Risks: raw-event handler returns `-1` for handled/ignored packets, so behavior relies on HID core conventions; only GFRM100 gets special treatment.
- Study notes: useful example of manually registering an undocumented report ID to make raw-event interception possible.

## `sources/bpf-next/drivers/hid/hid-glorious.c`
Purpose: HID driver for Glorious mice, mainly fixing broken report descriptors and normalizing device names.

- Important symbols/config: `glorious_report_fixup()` patches specific byte offsets for Model O/O-/D consumer reports and Model I keyboard usage minimum; `glorious_update_name()` maps product IDs to user-facing names.
- Dependencies: HID descriptor fixup, vendor/product IDs from `hid-ids.h`.
- Integration role: `glorious_probe()` sets `HID_QUIRK_INPUT_PER_APP`, parses HID, rewrites `hdev->name`, and starts the device.
- Risks: descriptor patching is hard-coded by descriptor size and offsets, so firmware changes can silently break matching.
- Study notes: compact example of one driver serving multiple closely related devices with both descriptor and presentation fixes.

## `sources/bpf-next/drivers/hid/hid-goodix-spi.c`
Purpose: SPI transport driver that instantiates a synthetic HID device for Goodix GT7986U touchscreen firmware.

- Important symbols/config: register/address constants define the device protocol; `struct goodix_hid_desc` mirrors the on-device HID descriptor; `goodix_hid_ll_driver` supplies custom parse/start/open/raw_request hooks; `GOODIX_HID_STARTED` gates IRQ report delivery.
- Dependencies: SPI core, GPIO reset, threaded IRQs, HID low-level driver API, PM ops, ACPI/OF/SPI ID tables.
- Integration role: `goodix_spi_probe()` sets up SPI/GPIO/buffers, confirms the device, boots firmware, creates a `hid_device` via `goodix_hid_init()`, then wires IRQ-driven input reports through `goodix_hid_irq()`. Raw HID GET/SET REPORT operations are translated into device-specific command packets.
- Risks: heavy reliance on exact register protocol and length fields; `goodix_hid_get_raw_report()`/`set_raw_report()` use fixed local buffer sizes; IRQ path trusts package chaining and length fields after only basic checks; suspend/resume directly toggles IRQ and power command sequencing.
- Study notes: this is transport emulation rather than a normal HID USB/I2C driver. Read in order: SPI read/write helpers, HID ll callbacks, IRQ handler, probe path.

## `sources/bpf-next/drivers/hid/hid-google-hammer.c`
Purpose: composite driver for Google Hammer-family keyboards/bases, handling tablet-mode state, Vivaldi metadata, and optional keyboard backlight.

- Important symbols/config: global `cbas_ec` state combines Chrome EC base-attached state with HID “keyboard folded” state; `hammer_kbd_leds` wraps a `led_classdev`; `HID_USAGE_KBD_FOLDED` and `HID_AD_BRIGHTNESS` detect special HID capabilities.
- Dependencies: HID core, Chrome EC notifier protocol, platform driver for EC switch bridge, input switch events, LED class, Vivaldi helpers (`hid-vivaldi-common.h`), ACPI/OF matching.
- Integration role: there are effectively two coupled drivers. `cbas_ec_driver` exposes a tablet-mode switch input from EC events. `hammer_driver` handles HID devices, filters folded usage from normal mapping, feeds folded events into shared tablet-mode state, and optionally registers keyboard backlight control.
- Risks: shared global `cbas_ec` means only one registration path is supported and state spans devices; coordination between EC events and HID folded events is subtle; backlight path depends on output report/raw request fallback and PM state transitions.
- Study notes: the core idea is state fusion: EC tells “base attached”, HID tells “base folded”. The driver converts both into `SW_TABLET_MODE`.

## `sources/bpf-next/drivers/hid/hid-google-stadiaff.c`
Purpose: adds rumble support for Google Stadia controllers over USB and Bluetooth.

- Important symbols/config: `STADIA_FF_REPORT_ID` identifies the output report; `struct stadiaff_device` stores magnitudes, work item, lock, and removal flag.
- Dependencies: HID report validation, memless FF, workqueues, spinlocks.
- Integration role: `stadia_probe()` disables generic FF, starts HID, then `stadiaff_init()` validates the rumble report and registers `FF_RUMBLE`. `stadiaff_play()` only updates cached state and schedules work; `stadiaff_work()` writes the actual report.
- Risks: assumes report field 0 contains exactly two magnitude values; async work means last-write-wins semantics under rapid updates; remove path must race-proof against queued work, handled by `removed` + `cancel_work_sync()`.
- Study notes: cleaner than older FF drivers because it validates the exact report ID instead of assuming first output report.

## `sources/bpf-next/drivers/hid/hid-gt683r.c`
Purpose: HID-driven LED controller for MSI GT683R laptop lighting panels.

- Important symbols/config: three panel slots (`back`, `side`, `front`), `enum gt683r_led_mode`, sysfs `mode` attribute under each LED classdev group.
- Dependencies: HID raw feature reports, LED class, workqueue, per-device mutex.
- Integration role: `gt683r_led_probe()` starts HID in `HID_CONNECT_HIDRAW` mode, registers three LED class devices, and defers hardware programming to `gt683r_led_work()`. The work item computes enabled panel bitmask and mode, then sends feature reports via `gt683r_leds_set()` and `gt683r_mode_set()`.
- Risks: per-update allocations for fixed 8-byte buffers are inefficient; `brightness_set` is async and does not report hardware failures to callers; sysfs `mode` is shared state duplicated under every LED device group.
- Study notes: good example of a HID driver that mostly exists to expose LEDs/sysfs, not input.

## `sources/bpf-next/drivers/hid/hid-gyration.c`
Purpose: small quirk driver for Gyration remotes, remapping vendor usages and synthesizing a button pulse for a generic desktop usage.

- Important symbols/config: `gyration_input_mapping()` maps Logitech-vendor-page usages to Linux keys like `KEY_DVD`, `KEY_RED`, etc.; `gyration_event()` special-cases generic desktop usage `0x82`.
- Dependencies: HID mapping helpers, input repeat capability.
- Integration role: the driver relies mostly on default HID parsing but overrides selected usages before they reach input.
- Risks: usage handling is sparse and hard-coded; unrecognized vendor usages fall through to generic mapping.
- Study notes: very lightweight “special keys only” HID quirk driver.

## `sources/bpf-next/drivers/hid/hid-haptic.c`
Purpose: shared HID haptics library implementing FF_HAPTIC support for HID devices that expose haptic usages and reports.

- Important symbols/config: mapping helpers (`hid_haptic_feature_mapping`, `hid_haptic_input_mapping`, `hid_haptic_input_configured`); effect/report builders (`fill_effect_buf`, `switch_mode`); FF callbacks (`hid_haptic_upload_effect`, `hid_haptic_playback`, `hid_haptic_erase`, `hid_haptic_destroy`); `hid_haptic_init()` does full allocation/setup.
- Dependencies: HID report model, Linux force-feedback core, workqueues, input multitouch pressure metadata.
- Integration role: intended to be called by concrete HID drivers during feature/input mapping and later initialized once the relevant auto/manual trigger reports are discovered. It builds report buffers per effect and submits them with `hid_hw_output_report` or raw-request fallback.
- Risks: `fill_effect_buf()` leaves `value` undefined for unrecognized usages before assigning `field->value[j]`; `hid_haptic_erase()` appears logically broken because `effect_set_default()` sets usage to NONE, so PRESS/RELEASE branches are unreachable in visible code; correctness depends on callers populating `hid_haptic_device` fields before `hid_haptic_init()`.
- Study notes: the most important conceptual split is autonomous device mode vs host-controlled mode, toggled through the auto-trigger report.

## `sources/bpf-next/drivers/hid/hid-haptic.h`
Purpose: shared declarations and stubs for HID haptics support.

- Important symbols/config: waveform ordinals `HID_HAPTIC_ORDINAL_WAVEFORMNONE/STOP`, modes `HID_HAPTIC_MODE_DEVICE/HOST`, `struct hid_haptic_effect`, `struct hid_haptic_device`, and `CONFIG_HID_HAPTIC`-guarded function prototypes/stubbed inline fallbacks.
- Dependencies: HID core types, input/FF types referenced through included headers.
- Integration role: lets individual HID drivers compile against a common interface regardless of whether haptics support is enabled.
- Risks: header exposes many mutable fields in `struct hid_haptic_device`, so callers must respect initialization ordering themselves.
- Study notes: use this alongside `hid-haptic.c` to understand required state each client driver must fill before calling `hid_haptic_init()`.

## `sources/bpf-next/drivers/hid/hid-holtek-kbd.c`
Purpose: fixes a broken Holtek keyboard report descriptor and reroutes LED output events to the keyboard’s boot interface.

- Important symbols/config: `holtek_kbd_rdesc_fixed` replaces the original descriptor for interface 1; `holtek_kbd_input_event()` forwards LED events to interface 0’s input device.
- Dependencies: USB interface numbering, HID report fixup, input `event` callback override, `usbhid` USB helpers.
- Integration role: on interface 1, `report_fixup` substitutes a corrected descriptor with sane consumer range plus an LED output block. `probe()` starts the device and then rewrites `input->event` handlers so lock LEDs are sent to the boot interface.
- Risks: depends on multi-interface device layout and interface numbers 0/1; input-event redirection assumes boot interface/input device exists and is initialized.
- Study notes: notable because it fixes both parsing and outbound LED transport, not just inbound usage interpretation.

## `sources/bpf-next/drivers/hid/hid-holtek-mouse.c`
Purpose: descriptor fixup driver for several Holtek-based gaming mice with invalidly huge consumer usage ranges.

- Important symbols/config: `holtek_mouse_report_fixup()` patches usage/logical maximum bytes from `0x7fff` to `0x2fff` at product-specific offsets, only on interface 1.
- Dependencies: USB interface numbering, HID parse/start path.
- Integration role: straightforward probe path after optional descriptor surgery.
- Risks: byte-offset matching is fragile and product-specific; if firmware layout changes, parsing can fail before fixup applies.
- Study notes: compare with `hid-holtek-kbd.c`; same vendor issue class, simpler remediation.

## `sources/bpf-next/drivers/hid/hid-holtekff.c`
Purpose: force-feedback support for Holtek On Line Grip gamepads.

- Important symbols/config: built under `CONFIG_HOLTEK_FF`; `HOLTEKFF_MSG_LENGTH` is 7-byte device command size; `holtekff_send()` writes command bytes into the output field; `holtekff_play()` converts rumble magnitudes into one device effect plus a start command.
- Dependencies: HID output reports, memless FF, fixed device command protocol documented in comments.
- Integration role: `holtek_probe()` parses/starts HID without generic FF, then `holtekff_init()` validates the first output report layout, sends device init stop commands, and registers `FF_RUMBLE`.
- Risks: protocol understanding is incomplete by comment admission; assumes exact 7-byte first output report; left/right motors collapse into a single 4-bit magnitude.
- Study notes: useful for seeing how Linux FF can wrap a vendor-defined command protocol rather than standard HID PID.

## `sources/bpf-next/drivers/hid/hid-huawei.c`
Purpose: report-descriptor replacement for Huawei CD30 keyboard.

- Important symbols/config: `huawei_cd30_kbd_rdesc_fixed` is a complete replacement descriptor; `huawei_report_fixup()` only applies it for product `USB_DEVICE_ID_HUAWEI_CD30KBD` on interface 1 when the current descriptor differs.
- Dependencies: USB interface numbering, HID report fixup, Huawei IDs from `hid-ids.h`.
- Integration role: descriptor-only quirk driver, no custom probe or event handling.
- Risks: matches only one product and one interface; replacement is all-or-nothing, so future firmware variants may need a different descriptor.
- Study notes: unlike many fixup drivers, this replaces the whole descriptor instead of patching selected bytes.

## `sources/bpf-next/drivers/hid/hid-hyperv.c`
Purpose: Hyper-V synthetic HID transport, bridging VMBus input protocol into a dynamically created HID device.

- Important symbols/config: synthetic protocol structs (`synthhid_*`, `pipe_prt_msg`), `struct mousevsc_dev` for VMBus/HID bridge state, `mousevsc_ll_driver` providing custom parse/raw hooks to HID core.
- Dependencies: Hyper-V VMBus APIs, HID low-level driver API, completion/wakeup handling.
- Integration role: `mousevsc_probe()` opens the VMBus channel, negotiates protocol/device info, allocates a HID device, injects the host-provided report descriptor, and registers it. `mousevsc_on_receive()` handles protocol response, initial descriptor blob, and input reports from the host. Separate `mousevsc_hid_driver` binds the synthetic HID device created with vendor/product `0x045E:0x0621`.
- Risks: protocol parsing trusts host data except for limited bounds checks; `mousevsc_hid_raw_request()` is a stub returning 0; resume reconnects VSP but visible code does not rebuild or revalidate report descriptors beyond reconnect; the SA-167 workaround mutates a descriptor byte by absolute offset.
- Study notes: this is another transport-emulation driver like Goodix, but over VMBus instead of SPI. Follow channel callback -> protocol handshake -> `hid_add_device()`.

## `sources/bpf-next/drivers/hid/hid-icade.c`
Purpose: translates iCade Bluetooth keyboard scancodes into arcade-style directional/button events.

- Important symbols/config: static `icade_usage_table` maps keyboard HID usages to target keys/buttons and press/release semantics; `icade_event()` ignores the device’s fake key-up pattern and emits translated events.
- Dependencies: HID keyboard usage mapping, custom `event`, `input_mapping`, and `input_mapped` hooks.
- Integration role: `input_mapping()` only maps known translated keyboard usages; `event()` converts incoming key-downs into target button state changes; non-iCade usages are largely suppressed.
- Risks: translation table is fixed and limited to usage IDs `<= 29`; unknown usages are intentionally ignored, so device variants with different scancodes would not work.
- Study notes: the long comment documents how the table was generated from HID keyboard usage mappings; the driver is effectively a keyboard-to-gamepad translator.

## `sources/bpf-next/drivers/hid/hid-ids.h`
Purpose: central vendor/device ID registry for HID drivers in this subtree.

- Important symbols/config: thousands of `USB_VENDOR_ID_*`, `USB_DEVICE_ID_*`, plus some `I2C_*` and bus-specific constants; include guard `HID_IDS_H_FILE`.
- Dependencies: consumed by nearly every HID driver for `HID_USB_DEVICE`, `HID_BLUETOOTH_DEVICE`, etc.
- Integration role: provides compile-time identity constants so per-device drivers stay readable and consistent.
- Risks: header is purely declarative, but duplication/inconsistency is possible in a file of this size; changes here can affect many unrelated drivers.
- Study notes: for this work item, relevant IDs include FT260, GreenAsia, Gembird, Glorious, Google, Goodix, MSI, Gyration, Holtek, Huawei, and iCade entries referenced by the corresponding drivers above.

## `sources/bpf-next/drivers/hid/hid-input-test.c`
Purpose: KUnit tests for HID battery/input helper behavior.

- Important symbols/config: `hid_test_input_update_battery_charge_status()` exercises `hidinput_update_battery_charge_status()`, and `hid_test_input_get_battery_property()` checks `hidinput_get_battery_property()` status translation.
- Dependencies: KUnit, HID battery/input internals, power-supply property values.
- Integration role: validates small logic units in HID input battery reporting without hardware involvement.
- Risks: coverage is narrow and only checks selected status transitions; relies on visible helper semantics rather than end-to-end HID device behavior.
- Study notes: useful as executable documentation for how HID battery “charging” usage feeds Linux `POWER_SUPPLY_PROP_STATUS`.
