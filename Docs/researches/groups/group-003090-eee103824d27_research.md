## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-camera.c`
- Purpose: Lenovo WMI event driver that exposes the camera shutter state as an input switch (`SW_CAMERA_LENS_COVER`).
- Important symbols: `WMI_LENOVO_CAMERABUTTON_EVENT_GUID`, `struct lenovo_wmi_priv`, `camera_shutter_input_setup()`, `lenovo_wmi_notify()`. Camera mode is treated as `0=closed`, `1=open`.
- Dependencies/integration: Uses the WMI bus for event delivery and the input subsystem for userspace-visible switch events. Probe only allocates state; the input device is created lazily on first valid notification.
- Behavior details: `lenovo_wmi_notify()` validates ACPI buffer shape, serializes with `notify_lock`, initializes the input device if missing, then reports switch state with `input_report_switch()` and `input_sync()`.
- Risks: Initial state depends entirely on first event; probe does not query firmware. Cleanup mixes `input_free_device()` on registration failure and `input_unregister_device()` on remove, so lifecycle correctness depends on `idev` only being non-NULL after successful registration.
- Study notes: The switch polarity is inverted relative to `camera_mode` (`SW_CAMERA_LENS_COVER=1` when camera is closed), which is easy to miss.

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-capdata.c`
- Purpose: Caches Lenovo “Capability Data” WMI blocks and exposes them to sibling drivers through the component framework and exported lookup helpers.
- Important symbols: GUIDs for `LENOVO_CAPABILITY_DATA_00`, `01`, and `FAN_TEST_DATA`; `struct cd_list`; `struct lwmi_cd_priv`; `lwmi_cd_match_add_all()`, `lwmi_cd00_get_data()`, `lwmi_cd01_get_data()`, `lwmi_cd_fan_get_data()`.
- Dependencies/integration: Central dependency for `lenovo-wmi-other`; also depends on ACPI notifier updates, WMI block queries, and component master/component relationships, including a nested “sub-master” flow for fan test data.
- Behavior details: `lwmi_cd_setup()` allocates a typed flex-array cache, then `lwmi_cd_cache()` populates it from `wmidev_block_query()`. `capdata01` registers an ACPI notifier and refreshes cache on `ACPI_AC_NOTIFY_STATUS`. `capdata00` may act as sub-master and optionally bind `FAN_TEST_DATA`.
- Risks: `cd_list->count` is `u8`, so very large instance counts would truncate after allocation. `lwmi_cd_cache()` silently skips malformed blocks instead of failing the device. Sub-master callback sequencing is subtle and intentionally defensive against reprobe/rebind edge cases.
- Study notes: This file is mostly infrastructure glue; the real exported contract is “typed cached lists plus component binding,” not direct sysfs or input functionality.

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-capdata.h`
- Purpose: Shared ABI/header for the Lenovo capdata driver family.
- Important symbols: support bits `LWMI_SUPP_VALID/GET/SET`; attribute ID masks; data structs `capdata00`, `capdata01`, `capdata_fan`; binder struct `lwmi_cd_binder`.
- Dependencies/integration: Included by `wmi-capdata.c` and consumers like `wmi-other.c`. Exposes the component-binding entrypoint and typed lookup helpers.
- Risks: The binder callback explicitly says the passed fan list pointer is callback-scoped and must not be retained; misuse would create lifetime bugs.
- Study notes: Attribute IDs are bitfield-composed across device/feature/mode/type, and that layout drives all cross-driver lookups.

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-events.c`
- Purpose: Normalizes Lenovo WMI event GUIDs into a blocking notifier chain for other Lenovo drivers.
- Important symbols: `THERMAL_MODE_EVENT_GUID`, `events_chain_head`, `lwmi_events_register_notifier()`, `devm_lwmi_events_register_notifier()`, `lwmi_events_notify()`.
- Dependencies/integration: Depends on WMI delivery and exports a notifier namespace `LENOVO_WMI_EVENTS`; `wmi-gamezone.c` is an obvious consumer from the visible subset.
- Behavior details: Only `LWMI_EVENT_THERMAL_MODE` is implemented. The notify path accepts only integer payloads, validates known thermal mode enum values, then broadcasts the mode to listeners.
- Risks: Unknown or malformed events are dropped. The notifier result is only checked for `NOTIFY_BAD`; partial-consumer disagreement is otherwise not surfaced.
- Study notes: This file deliberately keeps no policy; it is event fan-out infrastructure.

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-events.h`
- Purpose: Public header for the Lenovo events notifier API.
- Important symbols: `enum lwmi_events_type` currently only defines `LWMI_EVENT_THERMAL_MODE`; prototypes for raw and devm notifier registration.
- Dependencies/integration: Lightweight contract between the event source driver and consumers.
- Risks: Minimal surface area now, but enum values become a cross-module ABI once exported.
- Study notes: The header is intentionally sparse; semantics live in `wmi-events.c`.

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-gamezone.c`
- Purpose: Implements Lenovo Legion “GameZone” WMI support as a `platform_profile` provider and thermal-mode event participant.
- Important symbols: `LENOVO_GAMEZONE_GUID`; WMI method IDs `SMARTFAN_SUP/SET/GET`; `struct lwmi_gz_priv`; `lwmi_gz_profile_get()/set()`; DMI quirk table for broken extreme-mode firmware.
- Dependencies/integration: Uses `lwmi_dev_evaluate_int()` from helpers, subscribes to `LENOVO_WMI_EVENTS`, and exposes a notifier to `LENOVO_WMI_OTHER` so that “Other Mode” can query current thermal mode.
- Behavior details: Maps firmware thermal modes to standard `platform_profile` values. `current_mode` is cached under a spinlock and updated both on direct set/get and on WMI event notifications.
- Risks: Firmware support is version- and DMI-dependent; `PLATFORM_PROFILE_MAX_POWER` is gated by both reported support version and blacklist quirks. Mode-setting assumes firmware accepts enum values directly.
- Study notes: This file is the policy bridge between Lenovo-specific thermal mode values and generic Linux platform profile semantics.

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-gamezone.h`
- Purpose: Shared enums for GameZone interactions.
- Important symbols: `LWMI_GZ_GET_THERMAL_MODE` notifier command and `enum thermal_mode` values, including `EXTREME=0xE0` and `CUSTOM=0xFF`.
- Dependencies/integration: Used by both `wmi-gamezone.c` and `wmi-other.c`, and indirectly by the event path.
- Risks: These numeric values are firmware-facing and must stay stable across cooperating drivers.
- Study notes: `CUSTOM` mode is central because `wmi-other.c` only permits writes while the platform is in custom mode.

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-helpers.c`
- Purpose: Common helper for Lenovo WMI methods that return integer-like results.
- Important symbols: `lwmi_dev_evaluate_int()`.
- Dependencies/integration: Wraps `wmidev_evaluate_method()` and is imported by `wmi-gamezone.c` and `wmi-other.c`.
- Behavior details: Accepts either `ACPI_TYPE_INTEGER` or a buffer containing a little-endian `u32`, explicitly handling firmware that behaves like Windows’ buffer-normalizing WMI stack.
- Risks: Returns generic `-EIO` for ACPI method failure and `-ENXIO`/`-ENODATA` for malformed output; callers need to treat these as firmware contract failures, not just transient errors.
- Study notes: The buffer-to-`u32` fallback is the key compatibility detail here.

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-helpers.h`
- Purpose: Public declarations for Lenovo WMI helper routines and common method argument packing.
- Important symbols: `struct wmi_method_args_32` and `lwmi_dev_evaluate_int()`.
- Dependencies/integration: Shared by Lenovo WMI drivers that pass two 32-bit arguments or expect integer results.
- Risks: `wmi_method_args_32` is an ABI shape assumed by firmware-facing callers; field order matters.
- Study notes: Small header, but it standardizes how several Lenovo drivers marshal method payloads.

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-hotkey-utilities.c`
- Purpose: Lenovo “Super Hotkey Utility” extras driver exposing mic-mute and audio-mute LEDs via WMI.
- Important symbols: `LUD_WMI_METHOD_GUID`, `WMI_LUD_GET_SUPPORT`, `WMI_LUD_SET_FEATURE`, `struct wmi_led_args`, LED version constants, `lenovo_super_hotkey_wmi_led_init()`.
- Dependencies/integration: Uses WMI methods for capability/version probing and LED class devices for userspace control/triggers.
- Behavior details: Each LED is probed separately by querying a version selector through `GET_SUPPORT`; only exact expected version codes lead to LED registration. `brightness_set_blocking` emits a small packed argument to `SET_FEATURE`.
- Risks: Capability probing is strict; unexpected firmware versions silently disable support except for warning logs. ACPI return type handling only accepts integer support responses.
- Study notes: This is a feature-gated LED shim, not a hotkey event driver despite the name.

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-other.c`
- Purpose: Lenovo “Other Mode” driver that exposes tunables via `firmware_attributes_class` and fan RPM control/reporting via HWMON.
- Important symbols: `LENOVO_OTHER_MODE_GUID`; fan-related constants and attribute ID builders; `struct lwmi_om_priv`; notifier API `lwmi_om_register_notifier()`; HWMON methods `lwmi_om_fan_get_set()`, `lwmi_om_hwmon_read()/write()`; fw-attributes helpers and macros.
- Dependencies/integration: This is the main consumer of `wmi-capdata` component data, `wmi-gamezone` thermal-mode queries, and `wmi-helpers` method evaluation. It also uses `firmware_attributes_class` and `hwmon`.
- Behavior details: On component bind it acquires `cd00` and `cd01` lists plus optional fan-test data callback. Fan HWMON exposure is conditional on capdata support bits and optional min/max RPM constraints; sysfs tunables for CPU PPT-related limits are generated from static attribute-group macros and are writable only in custom thermal mode.
- Risks: HWMON visibility and write behavior are affected by module params `expose_all_fans` and `relax_fan_constraint`, both explicitly marked unsafe/cautionary. `last_target` is cached locally and may diverge from firmware if the EC changes it outside this driver. Attribute writes validate range but not step alignment.
- Study notes: This file is the integration hub of the Lenovo stack: components provide metadata, GameZone provides mode context, and this driver turns both into Linux-facing sysfs/HWMON interfaces.

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-other.h`
- Purpose: Public notifier API for `lenovo-wmi-other`.
- Important symbols: raw and devm notifier registration/unregistration prototypes.
- Dependencies/integration: Used by `wmi-gamezone.c` so Other Mode can ask GameZone for the current thermal mode.
- Risks: The interface is notifier-based rather than a typed function call, so command numbers and payload types are implicit contracts.
- Study notes: Small header, but it carries the cross-driver control path used for “custom mode” gating.

## `sources/bpf-next/drivers/platform/x86/lenovo/ymc.c`
- Purpose: Lenovo Yoga Mode Control driver that reports convertible/tablet posture as `SW_TABLET_MODE`.
- Important symbols: event/query GUIDs, `force` module parameter, DMI chassis whitelist, `lenovo_ymc_keymap`, `lenovo_ymc_notify()`.
- Dependencies/integration: Uses WMI both for event delivery and for querying current state, sparse-keymap for posture code translation, and also notifies the separate `ideapad-laptop` namespace.
- Behavior details: Every notify triggers a query method on a second GUID and reports the returned integer through the sparse keymap; probe also calls notify once to seed initial state.
- Risks: The WMI event payload is ignored and state always comes from a fresh method call. Force-loading bypasses the convertible chassis check. Query return type must be integer or the event is discarded.
- Study notes: The file models posture codes as switch events rather than hotkeys, which is why the sparse keymap entries use `KE_SW`.

## `sources/bpf-next/drivers/platform/x86/lenovo/yoga-tab2-pro-1380-fastcharger.c`
- Purpose: Supports the proprietary 12V fast-charge handshake on Lenovo Yoga Tablet 2 Pro 1380 devices.
- Important symbols: platform and serdev names, extcon name, retry/delay constants, `struct yt2_1380_fc`, `yt2_1380_fc_worker()`.
- Dependencies/integration: Combines platform-device bootstrap, manual serdev creation/binding, extcon charger-state notifications, pinctrl state switching, GPIO pin driving, and UART writes.
- Behavior details: On charger events, a worker retries a sequence: switch USB data pins to UART, verify DCP charger, send `"SC"` over UART, switch pins to GPIO-high, wait for voltage transition, then confirm `EXTCON_CHG_USB_FAST`.
- Risks: The flow is highly timing-sensitive and hardware-specific. Manual `device_driver_attach()` is unusual and depends on init ordering. Failed retries leave the system in UART mode only after explicit cleanup.
- Study notes: This is effectively a board bring-up/quirk driver rather than a generic power-supply driver.

## `sources/bpf-next/drivers/platform/x86/lenovo/yogabook.c`
- Purpose: Switches Yoga Book keyboard-half hardware between capacitive keyboard and Wacom digitizer modes, with both Android-style platform and Windows-style WMI entrypoints.
- Important symbols: `struct yogabook_data`, mode flags, shared workqueue logic `yogabook_work()`, per-transport probe/remove functions, PM callbacks, keyboard backlight helpers.
- Dependencies/integration: Talks to ACPI, GPIOs, PWM, LEDs, I2C child devices, platform driver, and WMI driver. It manages driver binding/unbinding of existing keyboard/digitizer devices via `device_release_driver()` and `device_reprobe()`.
- Behavior details: Mode changes are deferred to a workqueue because binding operations can call back into ACPI. Tablet-mode GPIO suppresses both keyboard and digitizer; explicit digitizer-mode toggles choose one of the two devices.
- Risks: This code assumes concrete child device names/ACPI IDs and active drivers. Runtime correctness depends on reprobe succeeding. Removal paths manually free IRQs and restore devices, so ordering matters.
- Study notes: The same core state machine is reused for two hardware variants; only discovery and backlight transport differ.

## `sources/bpf-next/drivers/platform/x86/lg-laptop.c`
- Purpose: Large LG Gram platform driver handling ACPI/WMI hotkeys, LEDs, sysfs platform features, battery charge limits, and a custom ACPI opregion.
- Important symbols: `lg_wmab()`, `lg_wmbb()`, `ggov()`, WMI GUIDs, sysfs attributes like `fan_mode`, `usb_charge`, `reader_mode`, `fn_lock`, battery threshold hooks, LED helpers, address-space handler functions.
- Dependencies/integration: Uses ACPI methods, WMI notify handlers, sparse-keymap/input, LED class, power-supply battery hooks, platform device creation, and custom ACPI address-space installation.
- Behavior details: Feature control is split between legacy WMAB and newer WMBB calls. The driver creates a synthetic platform device, optional LED classdevs, a WMI hotkey input device, and per-battery sysfs attributes. The opregion handler logs or acknowledges firmware accesses instead of implementing a large shared-memory protocol.
- Risks: Some protocol parsing is fragile and based on magic offsets in returned buffers. Product-name parsing drives `battery_limit_use_wmbb`; that heuristic can misclassify unknown naming schemes. Global singleton state (`pf_device`, `wmi_input_dev`) means the driver is not structured for multiple instances.
- Study notes: This file mixes several subsystems and hardware generations; separating “transport helpers” from “feature exports” is useful when reading it.

## `sources/bpf-next/drivers/platform/x86/meegopad_anx7428.c`
- Purpose: Powers on and validates the ANX7428 USB-C/DP controller on specific MeeGoPad boards.
- Important symbols: ACPI GPIO mapping, DMI whitelist, `anx7428_probe()`, register constants `VENDOR_ID`, `DEVICE_ID`, `TX_STATUS`, `OCM_STARTUP`.
- Dependencies/integration: Pure I2C probe driver using ACPI-provided GPIOs and SMBus register access, with a DMI gate and optional `force` override.
- Behavior details: Probe asserts enable/reset lines in a prescribed sequence, polls for the on-chip MCU startup bit, then reads vendor/device IDs for debug confirmation.
- Risks: This is a bring-up-only driver; it does not manage runtime behavior after power-on. DMI gating is narrow, and the warning path suggests unsupported systems can still be forced. Hardcoded delays and power sequencing come from an Android kernel reference.
- Study notes: The ACPI ID says `ANXO7418` while comments state the hardware is really 7428; that mismatch is an explicit platform quirk.

## `sources/bpf-next/drivers/platform/x86/meraki-mx100.c`
- Purpose: Board file for Cisco Meraki MX100, registering GPIO-backed LEDs and a reset button via software nodes.
- Important symbols: `tink_swnodes[]`, per-LED `property_entry` tables, reset key node, DMI table `tink_systems`, `tink_board_init()`.
- Dependencies/integration: Uses software node/property APIs plus generic `leds-gpio` and `gpio-keys-polled` platform drivers. Also directly pokes I/O port `0x530` to force GPIO60 into GPIO mode.
- Behavior details: On matching DMI, registers the node graph, instantiates the LED and key platform devices, and undoes that on exit.
- Risks: The raw `inl/outl` GPIO setup is chipset- and register-layout-specific. This file assumes the Intel GPIO controller is exposed as `gpio_ich`.
- Study notes: There is almost no runtime logic; the value is in the declarative topology encoded through software nodes.

## `sources/bpf-next/drivers/platform/x86/msi-ec.c`
- Purpose: Selects an MSI embedded-controller configuration based on firmware version and exposes battery charge thresholds through ACPI battery hooks.
- Important symbols: many `CONF*` tables, `CONFIGS[]`, `struct msi_ec_conf conf`, `load_configuration()`, threshold show/store helpers, `battery_hook`.
- Dependencies/integration: Depends on low-level EC read/write helpers from elsewhere, DMI only as a broad vendor hint, and the ACPI battery hook subsystem for sysfs exposure.
- Behavior details: Reads a fixed EC firmware-version string, matches it against hardcoded allowlists, copies the selected config into `conf`, then registers start/end charge-threshold attributes on batteries.
- Risks: Visible functionality here is limited, but the config table contains many “unknown” and “unsupported” sentinel addresses plus comments like “needs testing”; correctness is firmware-specific and incomplete by design. `MSI_EC_ADDR_UNKNOWN` and `MSI_EC_ADDR_UNSUPP` share the same value, so callers cannot distinguish them numerically.
- Study notes: Most of the file is configuration data, not control flow. The meaningful research target is how those structs encode per-model EC memory maps.

## `sources/bpf-next/drivers/platform/x86/msi-ec.h`
- Purpose: Defines the MSI EC configuration schema.
- Important symbols: firmware metadata addresses, sentinel addresses, sub-config structs for charge control, webcam, fn/win swap, cooler boost, shift mode, super battery, fan mode, temperature/fan telemetry, LEDs, keyboard backlight, and the top-level `struct msi_ec_conf`.
- Dependencies/integration: Consumed by `msi-ec.c`; likely intended to support additional feature code elsewhere, though not visible in this subset.
- Risks: Comments reveal uncertainty in several fields; the schema permits unsupported/unknown addresses, so consumers must validate before use.
- Study notes: The fixed-size `modes[5]` arrays simplify hardcoding but imply a small static feature space.

## `sources/bpf-next/drivers/platform/x86/msi-laptop.c`
- Purpose: Legacy MSI laptop support driver for EC-controlled backlight, radio toggles, sysfs platform features, RFKill integration, and hotkey interception via i8042.
- Important symbols: EC command constants, old/new EC masks, `struct quirk_entry`, backlight ops, many sysfs attributes, rfkill helpers, `msi_laptop_i8042_filter()`, DMI-based quirk selection.
- Dependencies/integration: Uses EC access, backlight, platform device/sysfs, rfkill, sparse-keymap input, i8042 keyboard filtering, ACPI video, and PM resume hooks.
- Behavior details: Behavior splits heavily by quirk flags: old EC models get vendor backlight and auto-brightness control, SCM models disable firmware Fn handling and synthesize RFKill/touchpad updates from keyboard-controller scan sequences. Wireless state may be read-only on some systems.
- Risks: Global mutable state and heavy quirking make control flow hard to reason about. Writes to EC bits are optimistic and minimally validated. Delayed work exists specifically because EC state may lag Fn-key hardware actions.
- Study notes: This file is a good example of a pre-WMI vendor driver that layers user-visible Linux interfaces over fragile EC and keyboard-controller contracts.

## `sources/bpf-next/drivers/platform/x86/msi-wmi-platform.c`
- Purpose: MSI WMI platform driver exposing raw WMI method access in debugfs and fan telemetry in HWMON.
- Important symbols: `MSI_PLATFORM_GUID`, `enum msi_wmi_platform_method`, `msi_wmi_platform_query()`, debugfs helper structs, `msi_wmi_platform_ec_init()`, `msi_wmi_platform_hwmon_init()`.
- Dependencies/integration: WMI transport plus mutex serialization, HWMON read-only fan channels, debugfs files for all WMI methods, DMI whitelist, and ACPI buffer parsing.
- Behavior details: Every WMI call uses a fixed 32-byte in/out buffer guarded by `wmi_lock`. Probe first validates WMI interface version, then EC flags/version, optionally creates per-method debugfs files, and registers four read-only fan inputs derived from raw tachometer periods.
- Risks: `force` is `module_param_unsafe` because it bypasses interface-version and platform checks. Debugfs exposes very low-level firmware calls directly; users can issue arbitrary 32-byte method payloads. The code assumes buffer[0] is a success flag for every method response.
- Study notes: This driver is closer to a firmware inspection/control surface than a polished feature driver.

## `sources/bpf-next/drivers/platform/x86/msi-wmi.c`
- Purpose: MSI WMI hotkey and backlight driver for WMI-capable notebooks.
- Important symbols: BIOS/event GUIDs, `msi_wmi_query_block()`, `msi_wmi_set_block()`, `backlight_map[]`, `msi_wmi_notify()`, event GUID selection table with `quirk_last_pressed`.
- Dependencies/integration: Uses raw WMI query/set block APIs, sparse-keymap input, and vendor backlight registration gated by `acpi_video_get_backlight_type()`.
- Behavior details: Installs one of two possible event GUID handlers, deduplicates noisy MSI event streams via a 50 ms `last_pressed` filter for one GUID, and optionally registers a 6-level platform backlight device using WMI instances 0/1.
- Risks: Backlight only works if firmware brightness values match `backlight_map[]`. Unknown events are logged but otherwise ignored. The deduplication quirk is timing-based and may suppress legitimate rapid presses.
- Study notes: Compared with `msi-laptop.c`, this is a much thinner WMI-native path focused on hotkeys and brightness only.

## `sources/bpf-next/drivers/platform/x86/mxm-wmi.c`
- Purpose: Tiny helper driver exposing MXM WMI calls for GPU mux-related firmware methods.
- Important symbols: `MXM_WMMX_GUID`, function IDs `MXDS` and `MXMX`, `mxm_wmi_call_mxds()`, `mxm_wmi_call_mxmx()`, `mxm_wmi_supported()`.
- Dependencies/integration: Uses raw `wmi_evaluate_method()` and exports GPL symbols for other kernel code.
- Behavior details: Builds a simple three-`u32` argument block and passes `adapter` as the WMI method selector.
- Risks: Very little validation and uses `printk()` directly. Return values are ACPI status codes on failure rather than normalized Linux errno values.
- Study notes: This file is essentially a firmware call wrapper, not a standalone feature implementation.

## `sources/bpf-next/drivers/platform/x86/nvidia-wmi-ec-backlight.c`
- Purpose: Registers a firmware-priority backlight device backed by NVIDIA’s WMI EC brightness interface.
- Important symbols: `wmi_brightness_notify()`, `nvidia_wmi_ec_backlight_update_status()`, `..._get_brightness()`, `WMI_BRIGHTNESS_GUID`, `force` module parameter.
- Dependencies/integration: Uses the shared `nvidia-wmi-ec-backlight` platform-data ABI for method/argument enums and cooperates with ACPI video backlight selection via `acpi_backlight_nvidia_wmi_ec`.
- Behavior details: The helper marshals a `struct wmi_brightness_args` into `wmidev_evaluate_method()` and reuses the same buffer for input/output. Probe verifies backlight policy, queries max/current brightness, then registers a `BACKLIGHT_FIRMWARE` device.
- Risks: Force-loading bypasses the normal backlight-source arbitration. The helper trusts the firmware-mutated in-place args struct after the call. Only the brightness-level method is used here even though the ABI appears broader.
- Study notes: This is a narrow transport adapter from a WMI EC method set into the generic Linux backlight subsystem.
