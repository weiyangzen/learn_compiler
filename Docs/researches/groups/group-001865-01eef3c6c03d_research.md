## `sources/bpf-next/drivers/hid/hid-quirks.c`
Purpose: central HID policy table and lookup layer for the HID core. It classifies devices into static quirks (`hid_quirks`), “special driver exists” matches (`hid_have_special_driver`), full ignore lists (`hid_ignore_list`), and mouse-interface-only ignore matches (`hid_mouse_ignore_list`), then merges those with runtime-added quirks.

Important symbols/configuration: `hid_ignore()` handles hardcoded vendor/product exceptions plus ELAN/Jabra/NCR special cases; `hid_lookup_quirk()` is the exported resolver; dynamic quirks live in `dquirks_list` guarded by `dquirks_lock` and are managed by `hid_modify_dquirk()`, `hid_quirks_init()`, and `hid_quirks_exit()`. Dependencies are the HID core match helpers (`hid_match_id`, `hid_match_one_id`), kernel list/mutex APIs, and ELAN ACPI IDs from `linux/input/elan-i2c-ids.h`.

Integration role and risks: this file decides whether a device is ignored, needs polling, skips init reports, or should defer to a specialized HID driver, so mistakes here change bind behavior system-wide. Risks are table drift, overlapping IDs, and subtle precedence rules: dynamic quirks override static lookup, `initial_quirks` are preserved, and ignore logic also depends on runtime fields like `name`, `version`, `type`, and `uniq`.

Study notes: the large ID tables are data-driven dispatch; the real logic is in the precedence chain and vendor-specific escape hatches. The ELAN and Jabra branches are good examples of matching on more than vendor/product.

## `sources/bpf-next/drivers/hid/hid-rapoo.c`
Purpose: tiny HID driver for a Rapoo 2.4G receiver that exposes browser back/forward buttons through an auxiliary input device. It only adds behavior on USB interface 1.

Important symbols/configuration: `rapoo_probe()` parses and starts generic HID handling, filters on `bInterfaceNumber == 1`, allocates a managed `input_dev`, and registers `KEY_BACK`/`KEY_FORWARD`; `rapoo_raw_event()` watches report ID 1 and decodes button bits `0x08`/`0x10`. Dependencies are standard HID, input, and USB interface accessors.

Integration role and risks: it layers an extra input device on top of default HID processing rather than replacing it. Main risk is report-format coupling: it assumes `data[1]` contains Rapoo button bits and silently ignores other interfaces or report layouts.

Study notes: this is a minimal example of using `raw_event` to synthesize Linux input events without custom HID report remapping.

## `sources/bpf-next/drivers/hid/hid-razer.c`
Purpose: BlackWidow-specific HID driver that remaps five macro usages to Linux `KEY_MACRO*` codes and sends a feature report to enable macro keys on a particular interface.

Important symbols/configuration: module parameter `macro_key_remapping` gates `razer_input_mapping()`; `blackwidow_init` is the 91-byte enable payload sent from `razer_probe()` when `hdev->type == HID_TYPE_USBMOUSE`; supported IDs are three BlackWidow variants. Dependencies are HID input mapping helpers and raw feature-report submission via `hid_hw_raw_request()`.

Integration role and risks: it augments generic HID startup with one device-specific initialization transaction and a custom input mapping hook. Risks are hardcoded usage IDs (`0x68`-`0x6c`), hardcoded buffer contents, and dependence on the “third device as mouse” enumeration convention.

Study notes: this file shows the split between `input_mapping` for semantic key translation and `probe` for out-of-band device configuration.

## `sources/bpf-next/drivers/hid/hid-redragon.c`
Purpose: descriptor fixup driver for the Redragon Asura keyboard. It patches a malformed HID report descriptor byte pair in place before normal parsing continues.

Important symbols/configuration: `redragon_report_fixup()` checks descriptor length and bytes 100/101, logs once, and rewrites `0x81 0x00` to `0x81 0x02`; only one USB ID is matched. Dependencies are only HID core fixup plumbing and device logging.

Integration role and risks: it is a pure preprocessing shim with no runtime event handling. Risk is byte-offset brittleness: if firmware revisions change descriptor layout, this fixup may stop matching or patch the wrong field.

Study notes: useful example of the narrowest possible HID driver, where `report_fixup` alone is enough.

## `sources/bpf-next/drivers/hid/hid-retrode.c`
Purpose: names the multiple logical inputs exposed by the Retrode 2 adapter and forces multi-input splitting for controller ports. It distinguishes SNES mouse, SNES/N64, and Mega Drive ports by report ID.

Important symbols/configuration: `retrode_input_configured()` uses `hi->report->field[0]->report->id` to choose a suffix and optional numbering, then assigns `hi->input->name`; `retrode_probe()` sets `HID_QUIRK_MULTI_INPUT`, parses, and starts HID. Dependencies are HID input configuration callbacks and devm string allocation.

Integration role and risks: it relies on generic HID parsing but improves device identity for each spawned input node. Risks are assumptions that `field[0]` exists and that report IDs stay stable across firmware/extensions.

Study notes: this is a clean example of customizing user-visible input naming without changing event semantics.

## `sources/bpf-next/drivers/hid/hid-rmi.c`
Purpose: HID transport bridge for RMI4 touch devices. It detects whether a HID device exposes the vendor reports needed for RMI, then translates HID feature/input/output reports into `rmi_transport_dev` read/write/reset operations and attention IRQ delivery.

Important symbols/configuration: `struct rmi_data` holds page state, report buffers, waitqueue, transport object, fake IRQ domain, and flags; `rmi_hid_read_block()`/`rmi_hid_write_block()` implement paged register access; `rmi_set_mode()` switches the device into attention-report mode; `rmi_raw_event()` demuxes read-data vs ATTN reports; `rmi_input_mapping()` suppresses generic HID input exposure for RMI collections; `rmi_probe()` validates report IDs `0x0f/0x0c/0x09`, allocates buffers, sets `HID_QUIRK_NO_INIT_REPORTS|HID_QUIRK_NO_INPUT_SYNC`, and registers the transport after input setup. Dependencies include HID, RMI core APIs, PM hooks, waitqueues, workqueues, IRQ domains, and input sync control.

Integration role and risks: this is the core adapter between HID transport and the generic RMI subsystem, including suspend/resume and synthetic IRQ handling. Risks are concurrency and protocol sensitivity: page switching is mutexed, reads depend on asynchronous report completion and retry timeouts, raw-event filtering assumes exact report IDs and sizes, and the global mutable `rmi_hid_pdata` is modified at probe time for physical-button devices.

Study notes: the important flow is `probe -> parse report capabilities -> hid_hw_start -> input_configured -> set RMI mode/page -> register transport`, and then `raw_event` becomes the data plane. The fake IRQ domain plus `generic_handle_irq()` is the key bridge into rmi-core.

## `sources/bpf-next/drivers/hid/hid-roccat-arvo.c`
Purpose: Roccat Arvo keyboard driver exposing vendor control/report channels through sysfs and a Roccat char device. It manages mode key state, key mask, active profile, button programming blobs, and info blobs.

Important symbols/configuration: sysfs text attrs are `mode_key`, `key_mask`, and `actual_profile`; binary attrs are `button` and `info`; USB transactions go through `roccat_common2_receive()/send()` under `arvo->arvo_lock`; `arvo_init_specials()` ignores the keyboard protocol interface and only binds special handling to the non-keyboard interface, then calls `roccat_connect()`. `arvo_raw_event()` forwards 3-byte special reports to userspace after translating them into `struct arvo_roccat_report`.

Integration role and risks: this driver augments generic HID input with a management/configuration plane and an event side channel for Roccat userspace. Risks are fragile parent walking (`dev->parent->parent`), tight coupling to protocol/interface layout, and direct trust in fixed-size opaque wire structs.

Study notes: this is representative of the older Roccat pattern: per-device sysfs schema, mutexed USB control transfers, and char-device event forwarding.

## `sources/bpf-next/drivers/hid/hid-roccat-arvo.h`
Purpose: local wire-format and device-state definitions for the Arvo driver. It documents command IDs, fixed-size feature payloads, special event encoding, and the in-memory `arvo_device`.

Important symbols/configuration: packed structs include `arvo_mode_key`, `arvo_key_mask`, `arvo_actual_profile`, `arvo_special_report`, and `arvo_roccat_report`; command enum values (`0x3`-`0x7`) are consumed by sysfs I/O paths in `hid-roccat-arvo.c`. `struct arvo_device` stores lock, current profile, and Roccat char-device state.

Integration role and risks: ABI relevance is high because userspace sysfs binaries and USB control payloads depend on these exact sizes and field orders. Risk is limited inline validation: many fields are still named `unknown`, so external semantics are partially opaque.

Study notes: this header is effectively the device protocol map for Arvo.

## `sources/bpf-next/drivers/hid/hid-roccat-common.c`
Purpose: shared Roccat USB HID helpers for feature report I/O, write-status polling, simple device-state init, and generic sysfs binary read/write handlers. It is the reusable transport layer used by many Roccat drivers in this subset.

Important symbols/configuration: `roccat_common2_receive()` and `roccat_common2_send()` wrap HID class control transfers; `roccat_common2_send_with_status()` waits for `ROCCAT_COMMON_COMMAND_CONTROL` to report success through `roccat_common2_receive_control_status()`; `roccat_common2_sysfs_read()/write()` implement the common `kobj -> hid drvdata -> usb_dev` traversal and locking pattern. Dependencies are USB control messaging, HID report request constants, sleeps, and mutexes.

Integration role and risks: every Roccat driver using the common macros depends on these helpers for wire-level correctness and serialization. Risks are full-buffer copies regardless of short transfer length, fixed delay-based polling, and transport assumptions that all devices use feature-report semantics plus the same “control status” protocol.

Study notes: if a Roccat sysfs operation misbehaves, this file is the first place to inspect before the device-specific driver.

## `sources/bpf-next/drivers/hid/hid-roccat-common.h`
Purpose: shared declarations and macro generators for Roccat common transport and sysfs glue. It standardizes command/status structs and code generation for binary sysfs attributes.

Important symbols/configuration: `struct roccat_common2_control` is the control-status wire struct; `struct roccat_common2_device` is the minimal common runtime state; macros such as `ROCCAT_COMMON2_SYSFS_RW` and `ROCCAT_COMMON2_BIN_ATTRIBUTE_RW` emit bin-attribute boilerplate with fixed mode/size/command bindings. Dependencies are USB/types plus the implementation in `hid-roccat-common.c`.

Integration role and risks: this header is the template engine for several later Roccat drivers, reducing duplication but also encoding conventions like exact sysfs permissions and handler signatures. Risk is macro opacity: generated code hides per-device behavior and can make subtle bugs harder to spot.

Study notes: compare this header with hand-rolled macro sets in `isku`, `koneplus`, `kovaplus`, and `pyra` to see the evolution from device-specific to shared patterns.

## `sources/bpf-next/drivers/hid/hid-roccat-isku.c`
Purpose: Roccat Isku/IskuFX keyboard driver that exports a large vendor configuration surface via sysfs and reports special button/profile events to a Roccat char device. It keeps the active profile cached.

Important symbols/configuration: `isku_set_actual_profile()` writes profile changes and `isku_profile_activated()` updates cache; many binary sysfs attributes are generated by local macros for macro maps, key groups, lighting, masks, talk/talkfx, reset, and info; `isku_init_specials()` only activates on `ISKU_USB_INTERFACE_PROTOCOL`; `isku_raw_event()` updates cached profile when a button report announces `ISKU_REPORT_BUTTON_EVENT_PROFILE`, then forwards a `struct isku_roccat_report`. Dependencies are HID/USB, Roccat common helpers, and the protocol constants in `hid-roccat-isku.h`.

Integration role and risks: this is both configuration interface and event bridge for userspace tooling; generic keyboard HID handling remains active underneath. Risks are large opaque binary blobs with size-only validation, duplicated sysfs boilerplate, and reliance on exact interface protocol matching.

Study notes: the important state flow is “special report updates cached profile,” which is then reused when forwarding later events.

## `sources/bpf-next/drivers/hid/hid-roccat-isku.h`
Purpose: protocol definitions for Isku feature reports, report sizes, command IDs, button report format, and device-local cached state.

Important symbols/configuration: size constants define the sysfs ABI, notably `ISKU_SIZE_MACRO = 0x823`; `enum isku_commands` maps command numbers; `struct isku_actual_profile`, `struct isku_report_button`, and `struct isku_roccat_report` define USB and char-device payloads; `struct isku_device` holds char-dev registration, lock, and active profile cache.

Integration role and risks: this header is the authoritative layout contract for `hid-roccat-isku.c`. Risk is sparse semantic naming for several commands and the large opaque buffers, which makes compatibility debugging dependent on device behavior rather than self-describing structs.

Study notes: size/command constants are the key data to cross-check when analyzing sysfs writes.

## `sources/bpf-next/drivers/hid/hid-roccat-kone.c`
Purpose: full-featured driver for the original Roccat Kone mouse, including cached settings/profiles, sysfs programming, TCU calibration control, and special-event forwarding. It handles both persistent configuration and runtime profile/DPI tracking.

Important symbols/configuration: low-level USB helpers `kone_receive()/send()` use custom `usb_control_msg` requests; `kone_get/set_settings()` and `kone_get/set_profile()` implement the device protocol; `kone_set_settings_checksum()` maintains the on-device checksum; sysfs exposes cached `settings`, five `profileN` blobs, actual DPI/profile, weight, firmware version, TCU, and startup profile; `kone_init_specials()` only attaches advanced behavior to the mouse interface. Runtime events are processed in `kone_raw_event()`, with `kone_keep_values_up_to_date()` and `kone_report_to_chrdev()` updating cached profile/DPI and forwarding OSD/macro events.

Integration role and risks: compared with the later Roccat drivers, this one contains more bespoke protocol handling and more cached state because the mouse protocol is less uniform. Risks are protocol fragility, checksum dependence, firmware-version-specific event quirks, and heavy trust in fixed struct layouts for on-device settings.

Study notes: `kone_check_write()` and the TCU calibration path are central to understanding why this driver needs sleeps, rereads, and explicit cache repair.

## `sources/bpf-next/drivers/hid/hid-roccat-kone.h`
Purpose: wire-format and cache-structure definitions for the original Kone protocol. It models profiles, button macros, lighting, settings, mouse event packets, and char-device reports.

Important symbols/configuration: `struct kone_profile` and `struct kone_settings` are large packed persistent blobs with checksums; `struct kone_mouse_event` defines the 12-byte interrupt packet including a `struct_group(wipe, ...)` region used by the runtime workaround; enums define button types, event kinds, commands, and polling rates. `struct kone_device` caches profiles/settings, runtime profile/DPI, last event, and firmware version.

Integration role and risks: this header is both protocol map and internal state schema for `hid-roccat-kone.c`. ABI sensitivity is high because sysfs binary files directly expose these layouts.

Study notes: the `struct_group(wipe, ...)` region matters because the driver zeroes it to suppress duplicate events on newer firmware.

## `sources/bpf-next/drivers/hid/hid-roccat-koneplus.c`
Purpose: driver for Roccat Kone[+]/KoneXTD, using the newer common Roccat transport. It exposes control/info/sensor/TCU/profile data via sysfs and forwards special button reports to userspace, while caching the active profile.

Important symbols/configuration: `koneplus_send_control()` selects per-profile views; local macros generate many bin attributes; profile-specific read-only attrs (`profileN_settings`, `profileN_buttons`) first issue a control-select request, then read the common data command; `actual_profile`/`startup_profile` sysfs setters both call `koneplus_set_actual_profile()` and emit a `koneplus_roccat_report`; `koneplus_keep_values_up_to_date()` watches button report type `PROFILE`. Dependencies are the Roccat common helper layer and protocol constants from `hid-roccat-koneplus.h`.

Integration role and risks: this is a management/event sidecar for the mouse interface while normal HID mouse input continues normally. Risks are profile index conventions (`0-4` internally, `1-5` on reports/sysfs presentation), control-request sequencing before reads, and dependence on opaque binary blobs for configuration.

Study notes: unlike original Kone, most transport complexity is delegated to `hid-roccat-common.c`; the interesting logic is profile selection and event translation.

## `sources/bpf-next/drivers/hid/hid-roccat-koneplus.h`
Purpose: protocol schema for Kone[+]/XTD command sizes, control selectors, profile records, special button reports, and driver cache state.

Important symbols/configuration: key structs are `koneplus_actual_profile`, `koneplus_info`, `koneplus_mouse_report_button`, and `koneplus_roccat_report`; enums define command numbers and report button types such as `PROFILE`, `QUICKLAUNCH`, `TIMER`, `CPI`, `SENSITIVITY`, and `MULTIMEDIA`. `struct koneplus_device` only caches active profile plus lock/char-dev state.

Integration role and risks: it underpins the sysfs ABI and char-device event ABI used by `hid-roccat-koneplus.c`. Risk is limited semantic documentation for many binary payloads and duplicated command value `0x0c` for both `TCU` and `TCU_IMAGE`, which only works because direction/size distinguish them.

Study notes: the `0-4` profile numbering is explicit here and drives several off-by-one conversions in the `.c` file.

## `sources/bpf-next/drivers/hid/hid-roccat-konepure.c`
Purpose: compact Roccat KonePure/Optical driver built almost entirely on the common Roccat helper macros. It exposes configuration blobs through sysfs and forwards special button reports to the Roccat char device.

Important symbols/configuration: local protocol is minimal, only `KONEPURE_MOUSE_REPORT_NUMBER_BUTTON` and `struct konepure_mouse_report_button`; sysfs bin attributes are emitted with `ROCCAT_COMMON2_BIN_ATTRIBUTE_*` macros for control, profile, profile_settings/buttons, macro, info, TCU, sensor, and talk. `konepure_init_specials()` only binds on the mouse interface and uses `struct roccat_common2_device` as runtime state.

Integration role and risks: this is the clearest “common framework” Roccat device in the subset, with almost no device-specific state beyond report forwarding. Risks are the same as the shared helper layer: opaque fixed-size blobs, interface-protocol dependence, and minimal validation on inbound events.

Study notes: useful reference for the simplest common-Roccat driver architecture.

## `sources/bpf-next/drivers/hid/hid-roccat-kovaplus.c`
Purpose: Roccat Kova[+] driver with cached per-profile settings/buttons, current CPI/sensitivity/profile tracking, sysfs configuration, and char-device event forwarding. It reads all five profile datasets at init and updates runtime state from special reports.

Important symbols/configuration: `kovaplus_select_profile()` issues per-profile control writes; `kovaplus_get_profile_settings/buttons()` populate caches; `kovaplus_convert_event_cpi()` normalizes device CPI event values; sysfs exposes common profile/control blobs plus read-only `profileN_settings/buttons` selectors and text attrs for current profile/CPI/sensitivity/firmware. `kovaplus_keep_values_up_to_date()` updates caches from report type `PROFILE_1`, `CPI`, or `SENSITIVITY`, while `kovaplus_report_to_chrdev()` suppresses `PROFILE_2` and repackages other events. Dependencies are the common Roccat transport and `hid-roccat-kovaplus.h`.

Integration role and risks: it sits between the device’s profile-oriented protocol and userspace tooling, keeping enough cache to interpret later events. Risks are timing sensitivity during initialization (`wait = 70` ms to prevent freezes), profile numbering conversions, and partial semantic knowledge of report/button types.

Study notes: the explicit sleep-based initialization is the standout operational detail here.

## `sources/bpf-next/drivers/hid/hid-roccat-kovaplus.h`
Purpose: protocol definitions for Kova[+] settings, buttons, info, report types, and driver cache layout.

Important symbols/configuration: `struct kovaplus_profile_settings` and `struct kovaplus_profile_buttons` are the cached per-profile blobs; `struct kovaplus_mouse_report_button` and its type enums define the runtime event stream; `struct kovaplus_roccat_report` is the forwarded userspace format; `struct kovaplus_device` caches current profile/CPI/X/Y sensitivity plus all five profile blobs.

Integration role and risks: the header directly shapes both sysfs blob sizes and event decoding in the driver. Risks are opaque `data[]` regions and device-specific CPI encoding that requires translation (`1,2,4,7` mapped to 1-4 logical levels).

Study notes: the cached profile arrays explain why the `.c` file can reconstruct current CPI/sensitivity locally.

## `sources/bpf-next/drivers/hid/hid-roccat-lua.c`
Purpose: very small Roccat Lua driver exposing only a single vendor control binary sysfs file. It has no custom event forwarding and no char-device integration.

Important symbols/configuration: `lua_sysfs_read()/write()` wrap `roccat_common2_receive()/send()` under `lua->lua_lock`; `LUA_BIN_ATTRIBUTE_RW(control, CONTROL)` generates `/sys/.../control`; `lua_init_specials()` allocates `struct lua_device` and installs the sysfs file directly on the USB interface kobject. Dependencies are HID, USB interface sysfs helpers, and `hid-roccat-common`.

Integration role and risks: unlike other Roccat drivers here, it uses a direct sysfs bin file on the interface device instead of a class-based Roccat char device. Risks are the simplified write path using `roccat_common2_send()` without post-write status checking and the different `kobj` traversal shape (`kobj_to_dev(kobj)` rather than `parent->parent`).

Study notes: this file is a useful contrast with the larger Roccat drivers because it shows the minimum needed for configuration-only support.

## `sources/bpf-next/drivers/hid/hid-roccat-lua.h`
Purpose: minimal protocol/state header for Lua.

Important symbols/configuration: only `LUA_SIZE_CONTROL`, `LUA_COMMAND_CONTROL`, and `struct lua_device { struct mutex lua_lock; }` are defined. There is no event or profile schema here.

Integration role and risks: the driver’s ABI surface is effectively just one 8-byte control blob. Risk is that the protocol semantics are completely opaque from this header alone.

Study notes: small enough that the `.c` file contains nearly all behavior.

## `sources/bpf-next/drivers/hid/hid-roccat-pyra.c`
Purpose: Roccat Pyra wired/wireless mouse driver with cached profile settings, settings sysfs, profile/button sysfs, and special-event forwarding. It tracks current profile and CPI and emits userspace events for profile/CPI/macro-like actions.

Important symbols/configuration: `pyra_send_control()` selects per-profile views; `pyra_get_settings()`/`pyra_set_settings()` manage the startup-profile settings blob; `pyra_sysfs_write_settings()` updates device settings, refreshes cached active profile, and emits a profile report; profile-specific bin attrs use control-select then read common commands; `pyra_keep_values_up_to_date()` watches profile/CPI special reports, and `pyra_report_to_chrdev()` only forwards press events for macro/shortcut/quicklaunch types. Dependencies are the Roccat common transport and the protocol header.

Integration role and risks: this driver provides both persistent configuration and runtime side-channel reporting while leaving normal HID mouse behavior intact. Risks are mixed profile numbering (`0-4` internal, `1-5` on reports), hand-maintained cache consistency, and a likely typo in `PYRA_BIN_ATTRIBUTE_R` (`.size_new` instead of `.size`), though that macro is not used in this file.

Study notes: this file shows the same Roccat pattern as Kova/KonePlus but with an extra writable `settings` blob that drives active-profile state.

## `sources/bpf-next/drivers/hid/hid-roccat-pyra.h`
Purpose: protocol map for Pyra settings, per-profile settings, info, event types, and driver cache layout.

Important symbols/configuration: `struct pyra_settings` contains only startup profile; `struct pyra_profile_settings` includes CPI, sensitivity, lighting, handedness, and checksum; event types distinguish profile stages, CPI, sensitivity, macro, shortcut, quicklaunch, tilt, and multimedia; `struct pyra_device` caches current profile/CPI plus all five profile-setting blobs.

Integration role and risks: sysfs binary payloads and runtime event decoding both depend on these packed layouts. Risks are several opaque/loosely documented fields and the two-step profile event model (`PROFILE_1` and `PROFILE_2`) that the driver must interpret carefully.

Study notes: this header is enough to understand why the driver can infer current CPI from cached profile settings.

## `sources/bpf-next/drivers/hid/hid-roccat-ryos.c`
Purpose: Roccat Ryos MK/Glow/Pro keyboard driver exposing a broad binary sysfs configuration surface and forwarding special report number 3 packets to userspace through the Roccat char device. It otherwise delegates device transport to the shared helper layer.

Important symbols/configuration: many `ROCCAT_COMMON2_BIN_ATTRIBUTE_*` macros declare keys, macros, lighting, reset, talk, stored/custom lights, and profile blobs; `RYOS_USB_INTERFACE_PROTOCOL` gates the special handling; `ryos_raw_event()` only forwards reports with `data[0] == 3`. Runtime state is just `struct roccat_common2_device`.

Integration role and risks: this is a common-Roccat keyboard management driver, not a custom input mapper. Risks are opaque large binary payloads, strict reliance on interface protocol 0, and no semantic validation of special reports before forwarding.

Study notes: compared with Isku, Ryos leans more heavily on the generic common macros and less on cached per-device state.

## `sources/bpf-next/drivers/hid/hid-roccat-savu.c`
Purpose: Roccat Savu mouse driver that exposes common configuration blobs via sysfs and forwards special mouse reports to the Roccat char device. It does not cache profile state locally.

Important symbols/configuration: bin attributes are generated for control, profile, general, buttons, macro, info, and sensor; `savu_report_to_chrdev()` repacks `struct savu_mouse_report_special` into `struct savu_roccat_report`; `savu_init_specials()` only activates on the mouse interface and uses `struct roccat_common2_device`. Dependencies are the common Roccat helper layer and protocol constants in `hid-roccat-savu.h`.

Integration role and risks: it is a straightforward common-Roccat sidecar driver with almost no device-specific policy beyond report repackaging. Risks are trusting all mouse-interface reports enough to forward them and the lack of any local state to correlate multi-step events.

Study notes: useful as another minimal “common helper + event forwarder” example.

## `sources/bpf-next/drivers/hid/hid-roccat-savu.h`
Purpose: small protocol header for Savu special reports and forwarded userspace report format.

Important symbols/configuration: `struct savu_mouse_report_special` models report number 3 with a type byte and two data bytes; enums define semantic types such as `PROFILE`, `QUICKLAUNCH`, `TIMER`, `CPI`, `SENSITIVITY`, and `MULTIMEDIA`; `struct savu_roccat_report` is the simplified forwarded form.

Integration role and risks: the `.c` file uses this header only for event forwarding, not configuration schema. Risk is limited documentation for how `data[2]` should be interpreted for each event type.

Study notes: the narrowed forwarded report explains why the Savu driver itself stays simple.
