## `sources/bpf-next/drivers/hid/hid-waltop.c`
- Purpose: HID quirk driver for several Waltop tablets whose stock report descriptors are invalid or incomplete; it replaces descriptors and patches incoming pen data.
- Important symbols: `*_RDESC_ORIG_SIZE` guards ensure fixups only apply to known firmware layouts; `slim_tablet_*`, `q_pad_rdesc_fixed`, `pid_0038_rdesc_fixed`, `media_tablet_*`, and `sirius_battery_free_tablet_rdesc_fixed` are full replacement descriptors.
- Runtime behavior: `waltop_report_fixup()` switches on `hdev->product` and swaps descriptor/size only on exact original length matches. `waltop_raw_event()` zeroes pen pressure when barrel buttons are active and remaps Sirius tilt bytes through `tilt_to_radians[]`, including Y-axis inversion.
- Dependencies: Linux HID core/module APIs plus USB IDs from `hid-ids.h`; no custom transport logic.
- Integration role: Pure quirk layer registered via `hid_driver.report_fixup` and `.raw_event`; it lets generic HID/input stack handle corrected reports after driver-specific cleanup.
- Risks/study notes: Hard-coded descriptors are firmware-shape dependent, so unnoticed descriptor revisions will silently fall back to broken generic parsing. The tilt conversion is heuristic and clamps at 60 degrees; correctness depends on user-space expecting the HID-standard tilt range.

## `sources/bpf-next/drivers/hid/hid-wiimote-core.c`
- Purpose: Main transport/protocol engine for Wii/Wii U peripherals over Bluetooth HID, including command queueing, synchronous memory/register transactions, device/extension detection, hotplug state management, sysfs control points, and report dispatch.
- Important symbols: `wiimote_hid_send()`, `wiimote_queue_worker()`, and `wiimote_queue()` implement an output FIFO; `select_drm()` and `wiiproto_req_*()` encode the Wii data-report mode protocol; `wiimote_cmd_*()` callers implement synchronous register/memory accesses; `handlers[]` maps report IDs and payload sizes to parser callbacks.
- Dependencies: Strongly coupled to `hid-wiimote.h` state/layout definitions and to module tables/callbacks from `hid-wiimote-modules.c`; optional debugfs hookup goes through `wiidebug_init()/deinit()`. Also depends on HID/input/workqueue/timer/completion primitives.
- Integration role: Central coordinator. It decides device type, loads/unloads feature modules, forwards incoming payload fragments to module callbacks (`in_keys`, `in_accel`, `in_ir`, `in_ext`, `in_mp`), and exposes sysfs attributes `extension` and `devtype`.
- Concurrency/state model: `state.lock` protects protocol flags and in-flight command state; `state.sync` serializes synchronous commands; output reports are decoupled through a workqueue-backed ring buffer; timer/work items drive Motion Plus polling and hotplug recovery.
- Risks/study notes: State transitions are complex and heuristic-heavy, especially around Motion Plus passthrough, extension hotplug, and DRM selection. `wiimote_hid_event()` matches handlers with `h->size < size`, not equality, so behavior relies on report lengths always exceeding payload-size entries by one byte for the report ID. Probe error paths also manually free `wdata->ir`/`accel`, implying partial-init cleanup assumptions worth checking against future changes.

## `sources/bpf-next/drivers/hid/hid-wiimote-debug.c`
- Purpose: Debugfs support for wiimote devices, exposing EEPROM reads and current/forced DRM mode.
- Important symbols: `struct wiimote_debug` stores per-device debugfs entries; `wiidebug_eeprom_read()` performs synchronized EEPROM reads through the core command path; `wiidebug_drm_show()/write()` inspects or overrides `state.drm`; `wiidebug_drmmap[]` gives string names for report modes.
- Dependencies: Depends directly on `hid-wiimote.h` command helpers/macros, `wdata->state.lock`, and HID debug directories (`hdev->debug_dir`).
- Integration role: Optional developer-facing instrumentation. `wiidebug_init()` is called by core probe and stores the debug object on `wdata->debug`; `wiidebug_deinit()` removes files during teardown.
- Risks: `wiidebug_drm_write()` clears/sets `WIIPROTO_FLAG_DRM_LOCKED` under `state.lock` and immediately queues a mode change, so forced modes can desynchronize expectations in the higher-level auto-selection logic. EEPROM access reads small chunks and reuses shared synchronous-command state, so misuse can contend with normal protocol operations.
- Study notes: Good entry point for understanding the driver’s command protocol because it exercises `RMEM`/EEPROM flow and DRM locking without introducing extra parsing logic.

## `sources/bpf-next/drivers/hid/hid-wiimote-modules.c`
- Purpose: Implements device-feature modules for wiimotes and extensions: keys, rumble, battery, LEDs, accelerometer, IR, Nunchuk, Classic Controller, Balance Board, Pro Controller, Drums, Guitar, Turntable, builtin/no Motion Plus, and Motion Plus itself.
- Important symbols: Each feature is a `struct wiimod_ops` with `probe/remove` and data handlers. Exported dispatch tables `wiimod_table[]`, `wiimod_ext_table[]`, and `wiimod_mp` are consumed by core. Module flags `WIIMOD_FLAG_INPUT`, `WIIMOD_FLAG_EXT8`, `WIIMOD_FLAG_EXT16` define input-device needs and minimum extension payload widths.
- Dependencies: Heavy use of input, LED, power-supply, workqueue, and sysfs APIs; depends on `wiiproto_req_*()` and shared `wiimote_data/state` fields from the header/core.
- Integration role: Translates protocol bytes into Linux subsystems. Core decides what to load; modules allocate/register input devices or other kernel interfaces and decode report fragments into key/axis/FF/battery/LED events.
- Risks: Many parsers are based on reverse-engineered bit layouts with Motion Plus and non-Motion Plus variants; small mistakes in flag state can corrupt decoding. Several open/close callbacks mutate `WIIPROTO_FLAG_EXT_USED`/`MP_USED` and force DRM reselection, so ordering bugs can affect data mode globally. The builtin/no-MP remove paths set flags instead of clearing them, which looks intentional only if unload never needs to restore prior state.
- Study notes: Best file for understanding user-visible capabilities. The per-extension comments document packet formats, calibration strategy, and where the implementation is heuristic rather than formally specified.

## `sources/bpf-next/drivers/hid/hid-wiimote.h`
- Purpose: Shared protocol/state header for the wiimote driver family.
- Important symbols: Protocol flag bitmasks (`WIIPROTO_FLAG_*`), request/report IDs in `enum wiiproto_reqs`, device/extension enums, `struct wiimote_state`, `struct wiimote_queue`, `struct wiimote_data`, and module interface `struct wiimod_ops`.
- Dependencies: Pulls in HID/input/LED/power/timer/completion/mutex APIs; exposes conditional debugfs hooks behind `CONFIG_DEBUG_FS`.
- Integration role: ABI between `hid-wiimote-core.c`, `hid-wiimote-modules.c`, and `hid-wiimote-debug.c`. Inline helpers centralize synchronous-command lifecycle (`wiimote_cmd_set`, `*_wait`, `*_complete`, `*_abort`) and raw-request wrapper macros (`wiiproto_req_rreg`, `wiiproto_req_reeprom`).
- Risks: The driver’s correctness depends on strict lock discipline documented only in comments on helpers; misuse of `state.lock` or `state.sync` would race command completion and hotplug transitions. `extension` is a union with only `input`, signaling future extensibility but currently relying on one active extension device at a time.
- Study notes: Read this before the `.c` files; it defines the state machine vocabulary, report mode names, and the separation between core transport and feature modules.

## `sources/bpf-next/drivers/hid/hid-winwing.c`
- Purpose: HID driver for WinWing Orion 2 throttle variants, adding custom button mapping, LED control, and optional rumble support for specific grips.
- Important symbols: `struct winwing_drv_data` carries LED/report buffers and deferred rumble state; `winwing_map_button()` maps sparse vendor button numbers to Linux keycodes; `winwing_led_write()` and `winwing_haptic_rumble()` emit vendor-specific output reports captured from the Windows app; `convert_magnitude()` compresses 16-bit FF magnitudes into device-scale bytes.
- Dependencies: HID core, HID input mapping, LED class, memless FF, workqueues, and `hidraw`-relevant output APIs (`hid_hw_output_report`).
- Integration role: Hooks `.input_mapping` to override button semantics, `.input_configured` to register LEDs/FF after generic input creation, and `.probe/.remove` to allocate state and start/stop hardware.
- Risks: Output report formats are reverse-engineered and hard-coded; firmware changes could break LEDs or rumble silently. `winwing_input_configured()` ignores the return from `winwing_init_ff()` and only returns LED init status. `remove()` calls `hid_hw_close()` even though probe only does `hid_hw_start()`, so lifecycle assumptions depend on HID core tolerating an unopened device.
- Study notes: The `driver_data` bit in `winwing_devices[]` is the feature switch for “grip with rumble and >32 buttons”; button ranges are intentionally non-contiguous because vendor numbering is sparse.

## `sources/bpf-next/drivers/hid/hid-xiaomi.c`
- Purpose: Minimal report-descriptor fixup for the Xiaomi Mi Silent Mouse so side buttons become visible.
- Important symbols: `MI_SILENT_MOUSE_ORIG_RDESC_LENGTH` guards the fixup; `mi_silent_mouse_rdesc_fixed[]` differs from stock by changing button `Usage Maximum` from 3 to 5; `xiaomi_report_fixup()` swaps in the replacement descriptor.
- Dependencies: HID core and USB IDs from `hid-ids.h`; Bluetooth transport matching via `HID_BLUETOOTH_DEVICE`.
- Integration role: Pure descriptor quirk driver with no custom event handling; once fixed, generic HID input mapping should expose the extra buttons.
- Risks: Fixup is length-based and product-specific only; firmware variants with different descriptor lengths will bypass it. The driver assumes the rest of the descriptor is valid enough to reuse unchanged.
- Study notes: Small example of the common HID-quark pattern: exact descriptor match, full replacement array, no runtime state.

## `sources/bpf-next/drivers/hid/hid-xinmo.c`
- Purpose: Corrects out-of-range negative axis values from Xin-Mo arcade controllers so generic HID input code does not discard them.
- Important symbols: `xinmo_event()` intercepts `ABS_X/ABS_Y/ABS_Z/ABS_RX`; values below `-1` are clamped by injecting an `input_event(..., -1)` and returning `1` to stop normal processing.
- Dependencies: HID core input-event hook and product IDs from `hid-ids.h`.
- Integration role: Very narrow event quirk layer for devices whose descriptors advertise logical minimum `-1` but hardware reports `-2`.
- Risks: It only patches four axes and only the lower bound; if firmware emits other invalid values they still flow through. Manual `input_event()` injection depends on `field->hidinput->input` being valid during callback execution.
- Study notes: Useful illustration of when a driver chooses event-time correction instead of descriptor replacement.

## `sources/bpf-next/drivers/hid/hid-zpff.c`
- Purpose: Adds force-feedback support for selected Zeroplus USB devices when `CONFIG_ZEROPLUS_FF` is enabled.
- Important symbols: `struct zpff_device` stores the chosen HID output report; `zpff_init()` validates output fields, creates a memless FF device, initializes report bytes, and submits an initial `SET_REPORT`; `zpff_play()` scales strong/weak magnitudes to 7-bit values and writes them into report fields 2 and 3.
- Dependencies: HID/input core, report validation/request helpers, and `CONFIG_ZEROPLUS_FF` build gating.
- Integration role: `zp_probe()` starts generic HID handling with force-feedback connection disabled (`HID_CONNECT_DEFAULT & ~HID_CONNECT_FF`) and then layers custom FF initialization on top.
- Risks: Assumes the first HID input and specific output report field indices/layout are stable across supported devices. The comment already notes datasheet/device disagreement on left/right motor ordering. `zp_probe()` ignores the return from `zpff_init()`, so FF init failures do not fail device probe.
- Study notes: Good example of HID report-field level FF implementation instead of raw output-byte construction.

## `sources/bpf-next/drivers/hid/hid-zydacron.c`
- Purpose: Driver for a Zydacron remote control with a broken report descriptor and custom key handling for specific consumer usages.
- Important symbols: `zc_report_fixup()` patches three invalid descriptor bytes in place after matching exact offsets/patterns; `zc_input_mapping()` remaps selected consumer usages to Linux keys and resets `last_key[]`; `zc_raw_event()` synthesizes press/release events for a small set of report IDs/usages and tracks up to four latched keys.
- Dependencies: HID input mapping/raw event hooks plus `hid-ids.h`.
- Integration role: Hybrid quirk driver: descriptor repair for parser success, mapping override for certain usages, and raw-event postprocessing for ephemeral key reports.
- Risks: Descriptor patching is offset-sensitive and mutates the original descriptor buffer directly. Raw handling only recognizes limited report IDs/data values, so unknown remote buttons stay generic or ignored. `last_key[]` assumes at most four concurrent tracked keys.
- Study notes: The combination of `input_mapping` and `raw_event` shows how drivers compensate both descriptor defects and odd runtime key-release behavior.

## `sources/bpf-next/drivers/hid/hidraw.c`
- Purpose: Character-device implementation exposing raw HID report traffic and raw-request ioctls to user space, without semantic parsing.
- Important symbols: Global device registry (`hidraw_major`, `hidraw_cdev`, `hidraw_table[]`, `minors_rwsem`); per-open state in `struct hidraw_list`; core file ops `hidraw_read/write/poll/open/release/ioctl`; exported transport hooks `hidraw_report_event()`, `hidraw_connect()`, and `hidraw_disconnect()`.
- Dependencies: VFS/char-device infrastructure, HID core raw request/output APIs, wait queues, fasync, rwsem/list/spinlock synchronization, and UAPI definitions from `<linux/hidraw.h>`.
- Integration role: Generic subsystem bridge between HID drivers and userspace tools. Individual HID transports call `hidraw_connect()`/`disconnect()` and feed inbound reports via `hidraw_report_event()`.
- Concurrency/lifecycle: `minors_rwsem` protects device table and open/existence refcount transitions; `list_lock` protects per-device reader lists; each open file has its own ring buffer and `read_mutex`. `hidraw_revoke()` marks only one open instance revoked via `HIDIOCREVOKE`.
- Risks: Buffer overflow policy is drop-on-full per reader, with no backpressure except missed events. Open/release paths rely on `hidraw_table[minor]` remaining valid while refs exist. IOCTL path multiplexes fixed-size and variable-size commands carefully, so future additions must preserve the `_IOC_*` validation rules.
- Study notes: This is infrastructure, not a device quirk. The best mental model is “raw access endpoint with per-fd queues plus direct GET/SET_REPORT plumbing.”

## `sources/bpf-next/drivers/hid/i2c-hid/Kconfig`
- Purpose: Build-time configuration menu for HID-over-I2C transport support and its firmware-environment frontends.
- Important symbols/configuration: `I2C_HID` is the menu root; `I2C_HID_ACPI`, `I2C_HID_OF`, `I2C_HID_OF_ELAN`, and `I2C_HID_OF_GOODIX` are selectable frontends; `I2C_HID_CORE` is the hidden common transport symbol selected by frontends.
- Dependencies: Root depends on `I2C`; most entries also depend on `DRM || !DRM`, which is the kernel idiom preventing built-in code from depending on modular DRM helpers. OF-specific frontends depend on `OF`; ACPI frontend depends on `ACPI`.
- Integration role: Defines which modules are built (`i2c-hid-acpi`, `i2c-hid-of`, `i2c-hid-of-elan`, `i2c-hid-of-goodix`, plus shared `i2c-hid` core).
- Risks: The hidden `I2C_HID_CORE` symbol must remain selected by every frontend; forgetting that would break shared-object linkage. The DRM dependency is easy to misread but is intentional module/built-in compatibility plumbing.
- Study notes: This file documents intended platform split: ACPI systems, generic OF systems, and vendor-specific OF shims for Elan/Goodix.

## `sources/bpf-next/drivers/hid/i2c-hid/Makefile`
- Purpose: Object composition and module wiring for HID-over-I2C.
- Important symbols/configuration: `obj-$(CONFIG_I2C_HID_CORE) += i2c-hid.o`; `i2c-hid-objs = i2c-hid-core.o`; `i2c-hid-$(CONFIG_DMI) += i2c-hid-dmi-quirks.o`; separate objects are built for ACPI/OF/vendor frontends.
- Dependencies: Mirrors Kconfig symbol structure; optional DMI quirks are folded into the shared `i2c-hid.o`.
- Integration role: Makes `i2c-hid.o` the reusable transport library and builds small platform glue modules (`i2c-hid-acpi.o`, etc.) against it.
- Risks: Link composition is split between the common object and per-platform frontends, so symbol visibility and init ordering depend on keeping shared code in `i2c-hid-core.o` rather than duplicating it.
- Study notes: Short but important for understanding that `i2c-hid-acpi.c` is not standalone; it is only a probe wrapper around the common core.

## `sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-acpi.c`
- Purpose: ACPI-specific probe/shutdown wrapper for HID-over-I2C devices.
- Important symbols: `struct i2c_hid_acpi` embeds `struct i2chid_ops` plus the ACPI companion device; `i2c_hid_acpi_blacklist[]` blocks known bogus PNP0C50 claimants; `i2c_hid_guid` identifies the ACPI `_DSM` used to fetch the HID descriptor address; `i2c_hid_acpi_get_descriptor()` performs that `_DSM` call.
- Dependencies: ACPI subsystem, I2C client probing, common `i2c-hid.h` core interface, and `i2c_hid_core_probe/remove/shutdown` plus `i2c_hid_core_pm`.
- Integration role: Platform glue. It extracts the HID descriptor address from firmware, fixes device power state, and then hands off to `i2c_hid_core_probe()` with ACPI-specific `restore_sequence` and `shutdown_tail` callbacks.
- Risks: The descriptor-address path depends entirely on firmware `_DSM` correctness; failure returns `-ENODEV`. `i2c_hid_acpi_restore_sequence()` calls `i2c_hid_acpi_get_descriptor()` but ignores the returned address, so its value is meaningful only if the side effect matters to firmware/power sequencing. Blacklist maintenance is critical because misidentified PNP0C50 devices can otherwise bind incorrectly.
- Study notes: This file is intentionally thin; the real transport logic is in unseen `i2c-hid-core`. The key ACPI-specific behavior here is `_DSM` descriptor discovery plus power-management hooks.
