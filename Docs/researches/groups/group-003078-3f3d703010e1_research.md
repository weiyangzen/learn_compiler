## `sources/bpf-next/drivers/platform/surface/surface_dtx.c`
- Purpose: Surface Book detach-system driver for SSAM/BAS; exposes a misc char device (`surface/dtx`) plus tablet-mode switch updates so userspace can request/confirm/cancel detach and consume detach events.
- Important symbols: `sdtx_device` owns SSAM controller, miscdevice, client list, delayed work, cached state, notifier; `sdtx_client` holds per-open FIFO/event state. SSAM commands are declared via `SSAM_DEFINE_SYNC_REQUEST_*` for latch operations and state queries.
- Event/data path: ACPI/EC-originated SSAM notifications are translated in `sdtx_notifier()` into `SDTX_EVENT_*` records and pushed into per-client KFIFOs via `sdtx_push_event()`. IOCTLs mirror the firmware commands and query helpers.
- Concurrency/integration: read/write locking is layered carefully (`ddev->lock`, `write_lock`, `client_lock`, per-client `read_lock`), with delayed work to reconcile stale base/mode/latch state after events, resume, or EC lag. Also registers an `input_dev` to emit `SW_TABLET_MODE`.
- Risks: `__sdtx_device_state_update_latch()` appears inconsistent with the notifier path, setting `event.e.length = sizeof(struct sdtx_base_info)` and `event.e.code = SDTX_EVENT_BASE_CONNECTION` while writing latch status; that looks like a likely event-format bug. Event buffer overruns only warn and drop data. Device-mode validity depends on empirical delays (`100ms`), so timing-sensitive regressions are possible.
- Study notes: follow lifecycle in `sdtx_device_init()`/`sdtx_device_destroy()` first, then notifier/workqueue interplay, then userspace ABI (`surface_aggregator/dtx.h`) because most semantics are translations from firmware enums.

## `sources/bpf-next/drivers/platform/surface/surface_gpe.c`
- Purpose: small Surface lid/GPE helper that enables wake-from-suspend on specific Intel Surface models by marking and masking the correct ACPI GPE.
- Important symbols/config: per-model `property_entry` tables define `"gpe"` values; `dmi_lid_device_table` maps DMI matches to one of those tables. PM hooks call `surface_lid_enable_wakeup()` on suspend/resume.
- Integration role: module init performs DMI gating, registers a synthetic platform driver/device pair, and attaches a software node carrying the chosen GPE property.
- Dependencies: ACPI GPE helpers (`acpi_mark_gpe_for_wake`, `acpi_enable_gpe`, `acpi_set_gpe_wake_mask`), DMI matching, firmware-node software nodes.
- Risks: device support is entirely table-driven; missing or wrong GPE numbers will silently make lid wake fail. Probe converts ACPI errors to `-EINVAL`, so diagnosis relies on logs.
- Study notes: this is build-time independent from SSAM; the key thing to inspect alongside it is the DMI coverage table and the synthetic platform-device pattern.

## `sources/bpf-next/drivers/platform/surface/surface_hotplug.c`
- Purpose: Surface Book hot-plug bridge for dGPU/base-related GPIO interrupts when the PCIe device is too deeply powered down to raise native hotplug signals.
- Important symbols: ACPI GPIO mappings (`shps_acpi_gpios`), DSM GUID/function enum, `shps_device` arrays for per-IRQ lock/GPIO/IRQ. `shps_dsm_notify_irq()` reads GPIO level and forwards it to firmware via `_DSM`.
- Integration role: platform driver for ACPI HID `MSHW0153`; on probe it binds ACPI GPIOs, requests threaded IRQs for supported DSM-backed interrupt types, then immediately syncs current state by issuing DSM notifications.
- Dependencies: ACPI `_DSM`, GPIO descriptor API, threaded IRQs, ACPI GPIO mapping support.
- Risks: IRQ type lookup in `shps_handle_irq()` is linear and assumes only its own registered IRQs arrive. DSM availability is per-interrupt and optional; unsupported base-presence handling on some models is intentionally skipped.
- Study notes: the main behavior is “GPIO edge -> DSM notification -> ACPI device-check elsewhere”; there is no direct PCI/hotplug logic here.

## `sources/bpf-next/drivers/platform/surface/surface_platform_profile.c`
- Purpose: SSAM-based platform profile driver that maps Surface thermal/fan EC profiles to Linux `platform_profile`.
- Important symbols: `ssam_tmp_profile` and `ssam_fan_profile` enums encode firmware values; `ssam_platform_profile_device` stores `ssam_device`, returned platform-profile device, and `has_fan` property.
- Integration role: binds SSAM device `SSAM_SDEV(TMP, SAM, 0x00, 0x01)`, registers `platform_profile` ops, and optionally mirrors the profile into FAN module settings when `"has_fan"` is true.
- Dependencies: SSAM request macros, `linux/platform_profile.h`, firmware device properties.
- Risks: TMP and FAN profile values intentionally differ; mapping bugs would be silent but user-visible. `profile_set` updates TMP first, FAN second, so failures after TMP succeeds can leave the system partially updated.
- Study notes: read the conversion helpers first; they define the ABI contract between Linux platform-profile options and EC-specific values.

## `sources/bpf-next/drivers/platform/surface/surfacepro3_button.c`
- Purpose: ACPI-notify input driver for Surface Pro 3/4 button device (`VGBI`) handling power, home, and volume keys.
- Important symbols/config: HID filters `MSHW0028`/`MSHW0040`, object name check `VGBI`, notify codes `0xc0`-`0xc8`, and `_DSM` gating for `MSHW0040` via OEM Platform Revision.
- Integration role: allocates one input device, installs an ACPI device notify handler, converts notify codes into key events, and uses wakeup events during suspend.
- Dependencies: platform device with ACPI companion, input core, ACPI notify APIs, `_DSM` evaluation.
- Risks: `surface_button_check_MSHW0040()` treats absence/failure of `_DSM` as “bind here”; that is deliberate but firmware-fragile. Tablet mode notify is logged once and ignored.
- Study notes: the interesting part is the MSHW0040 filter, which prevents binding on newer devices sharing the same HID but different semantics.

## `sources/bpf-next/drivers/platform/wmi/Kconfig`
- Purpose: top-level configuration for ACPI WMI core.
- Important config: `ACPI_WMI` depends on `ACPI && X86`, selects `NLS`; `ACPI_WMI_LEGACY_DEVICE_NAMES` restores old GUID-based naming and may break duplicate-GUID registration.
- Integration role: gates the WMI core and pulls in `drivers/platform/wmi/tests/Kconfig`.
- Risks: legacy naming is explicitly a compatibility knob with corner-case failures for duplicated GUIDs.
- Study notes: the naming option matters because `core.c` has special duplicate-GUID handling tied to it.

## `sources/bpf-next/drivers/platform/wmi/Makefile`
- Purpose: build plumbing for the WMI core and its tests.
- Important entries: `wmi-y := core.o marshalling.o string.o`; `obj-$(CONFIG_ACPI_WMI) += wmi.o`; tests subtree always descended into via `obj-y += tests/`.
- Integration role: combines core bus/ABI code with marshalling/string helpers into the `wmi` object.
- Risks: none in behavior; the always-enter-tests pattern still relies on per-test Kconfig to decide whether test objects are built.
- Study notes: use this with the test `Makefile` to understand what is production code vs KUnit-only export surface.

## `sources/bpf-next/drivers/platform/wmi/core.c`
- Purpose: ACPI-WMI mapper core implementing the WMI bus, GUID discovery from `_WDG`, device instantiation, sysfs/uevent exposure, event delivery, and both deprecated GUID-string APIs and newer `wmidev_*` APIs.
- Important symbols: `guid_block` mirrors firmware `_WDG` entries; `wmi_block` wraps a `wmi_device` plus ACPI metadata, notify lock, legacy handler, and duplicate-GUID flags. Device types split into event/method/data with different sysfs groups.
- Integration role: probes ACPI `PNP0C14`, creates a `wmi_bus-*` parent device, parses `_WDG`, registers child WMI devices, and dispatches ACPI notify events through `_WED` to bound WMI drivers and legacy handlers. Exports a large ABI used by vendor WMI drivers under `drivers/platform/x86`.
- Dependencies/configuration: ACPI object evaluation, GUID parsing, `CONFIG_ACPI_WMI_LEGACY_DEVICE_NAMES`, IDA for device IDs, device links to delay consumer probing until all child WMI devices exist.
- Risks: many legacy entry points collapse errors to generic `AE_ERROR`/`-EIO`, hiding root causes. `parse_wdg()` skips bad GUID blocks and continues, so partial firmware breakage may be easy to miss. Duplicate GUIDs are supported, but legacy singleton assumptions are still enforced for older drivers.
- Study notes: study order should be `parse_wdg()` -> `wmi_create_device()` -> `wmi_dev_probe()` -> `wmi_notify_device()`. The helper file `marshalling.c` is effectively part of the modern ABI layer for method/data/event payloads.

## `sources/bpf-next/drivers/platform/wmi/internal.h`
- Purpose: internal header exposing only marshalling helpers used across WMI core/tests.
- Important symbols: `wmi_unmarshal_acpi_object()` and `wmi_marshal_string()`.
- Integration role: keeps cross-file helper declarations out of public kernel WMI headers.
- Risks: minimal; it assumes consumers know `union acpi_object` and `struct wmi_buffer` layouts from external headers.
- Study notes: this file marks the boundary between public WMI API and internal payload-conversion code.

## `sources/bpf-next/drivers/platform/wmi/marshalling.c`
- Purpose: converts ACPI objects/packages into packed WMI buffers and converts WMI UTF-16-like string buffers back into ACPI ASCII strings.
- Important symbols: `wmi_adjust_buffer_length()`, `wmi_obj_transform_simple()`, `wmi_unmarshal_acpi_object()`, `wmi_marshal_string()`. Layout rules: integers become 32-bit LE, strings become `struct wmi_string` with UTF-16LE chars plus terminating NUL, buffers copy raw.
- Integration role: used by `core.c` for modern `wmidev_invoke_*`, `wmidev_query_block`, and event unmarshalling; exported for KUnit with `EXPORT_SYMBOL_IF_KUNIT`.
- Dependencies: ACPI object model, alignment helpers, overflow-safe size math, `struct wmi_string` from `<linux/wmi.h>`.
- Risks: nested packages are unsupported and return protocol errors; ACPI strings are forced to ASCII on marshal-back, so non-ASCII content is rejected. The 8-byte alignment guarantee relies on rounded allocation size when `ARCH_KMALLOC_MINALIGN < 8`.
- Study notes: the code is very layout-sensitive; the companion KUnit tests are the best executable documentation for expected byte sequences and failure modes.

## `sources/bpf-next/drivers/platform/wmi/string.c`
- Purpose: UTF-16LE/UTF-8 conversion helpers for `struct wmi_string`.
- Important symbols: `wmi_string_to_utf8s()` uses `utf16s_to_utf8s`, NUL-terminates output, and returns produced byte count; `wmi_string_from_utf8s()` does the inverse and sets the WMI length field including trailing UTF-16 NUL.
- Integration role: generic utility layer exported to WMI consumers, separate from ACPI-object marshalling.
- Dependencies: NLS conversion helpers, `struct wmi_string`, endian helpers.
- Risks: conversion truncates when buffers are sized to leave room for a NUL terminator; invalid UTF-8/UTF-16 is delegated to helper behavior, so callers need to interpret partial conversion carefully.
- Study notes: note the semantic difference from `wmi_marshal_string()` in `marshalling.c`: this file supports full UTF-8/UTF-16 conversion, while ACPI method strings are restricted to ASCII.

## `sources/bpf-next/drivers/platform/wmi/tests/Kconfig`
- Purpose: KUnit configuration for WMI helper tests.
- Important config: `ACPI_WMI_MARSHALLING_KUNIT_TEST` and `ACPI_WMI_STRING_KUNIT_TEST`, both defaulting on under `KUNIT_ALL_TESTS`.
- Integration role: keeps helper-level tests close to the core WMI implementation.
- Risks: none in runtime behavior; only affects test build coverage.
- Study notes: these tests cover helper semantics, not end-to-end ACPI/WMI firmware interaction.

## `sources/bpf-next/drivers/platform/wmi/tests/Makefile`
- Purpose: build rules for the WMI KUnit suites.
- Important entries: `wmi_marshalling_kunit.o` and `wmi_string_kunit.o` are each controlled by their respective Kconfig symbols.
- Integration role: plugs test objects into the `drivers/platform/wmi/tests` subtree.
- Risks: none.
- Study notes: matches the helper split in production code exactly: marshalling vs string conversion.

## `sources/bpf-next/drivers/platform/wmi/tests/marshalling_kunit.c`
- Purpose: parameterized KUnit coverage for `wmi_unmarshal_acpi_object()` and `wmi_marshal_string()`.
- Important symbols: fixtures for integer/string/buffer/package encodings, invalid ACPI objects (nested package, reference, processor, power resource), and malformed WMI strings (empty, oversized, undersized, non-ASCII).
- Integration role: executable spec for packed-buffer layout, alignment guarantees, minimum-size rejection, and string ASCII validation.
- Risks surfaced by tests: nested packages are intentionally unsupported; minimum-size checks return failure even when object conversion would otherwise succeed; malformed WMI string lengths are rejected.
- Study notes: the expected byte arrays are the clearest reference for ABI-relevant packing rules in `marshalling.c`.

## `sources/bpf-next/drivers/platform/wmi/tests/string_kunit.c`
- Purpose: KUnit coverage for UTF-8/WMI string conversion helpers.
- Important symbols: cases cover ASCII, extended Latin characters, surrogate-pair/multi-code-point strings, padded strings, oversized declared length, and invalid UTF-16 surrogate data.
- Integration role: verifies that conversions NUL-terminate, tolerate padding/oversized buffers reasonably, and reject invalid UTF-8 input on reverse conversion.
- Risks surfaced by tests: `wmi_string_to_utf8s()` may ignore padded trailing NULs and oversized extra content after the first NUL; `wmi_string_from_utf8s()` rejects invalid UTF-8 with `-EINVAL`.
- Study notes: these tests document behavior under malformed-but-common firmware strings better than the implementation comments alone.

## `sources/bpf-next/drivers/platform/x86/Kconfig`
- Purpose: umbrella Kconfig for x86 platform-specific drivers, including WMI consumers.
- Important config relevant here: `WMI_BMOF`, `ACER_WIRELESS`, `ACER_WMI`, and many other vendor drivers gated under `X86_PLATFORM_DEVICES`. `ACER_WMI` depends on `ACPI_WMI`, `ACPI_EC`, input/backlight/rfkill/hwmon pieces, and selects `ACPI_PLATFORM_PROFILE`.
- Integration role: this is where WMI core support becomes consumable by vendor drivers in `drivers/platform/x86`.
- Risks: dependency chains are deep; disabling `ACPI_WMI` removes a broad set of laptop feature drivers.
- Study notes: for this subset, the key relationship is `ACER_WMI -> ACPI_WMI`; the core bus lives under `drivers/platform/wmi`, while most vendor clients are selected here.

## `sources/bpf-next/drivers/platform/x86/Makefile`
- Purpose: build map for x86 platform drivers.
- Important entries: `obj-$(CONFIG_WMI_BMOF) += wmi-bmof.o`, `obj-$(CONFIG_ACER_WIRELESS) += acer-wireless.o`, `obj-$(CONFIG_ACER_WMI) += acer-wmi.o`, plus many other vendor WMI clients.
- Integration role: ties WMI vendor modules to the x86 platform-drivers menu and preserves ordering constraints such as `toshiba_acpi` linking after WMI.
- Risks: ordering comments show some drivers depend on WMI devices existing before their init path runs.
- Study notes: use this file to see which vendor drivers are separate modules versus subdirectories.

## `sources/bpf-next/drivers/platform/x86/acer-wireless.c`
- Purpose: minimal ACPI notify driver for Acer airplane-mode/wireless hotkey device `10251229`.
- Important symbols: ACPI notify code `0x80` is the only recognized event and is emitted as a transient `KEY_RFKILL` press/release on a simple input device.
- Integration role: standalone alternative to the larger `acer-wmi` path; binds by ACPI HID rather than WMI GUID.
- Dependencies: ACPI companion/notify APIs, input subsystem, platform device enumeration.
- Risks: unknown notify values only log; there is no stateful rfkill synchronization, only key-event generation.
- Study notes: this file is intentionally tiny and easy to contrast with `acer-wmi.c`, which manages actual device state and multiple subsystems.

## `sources/bpf-next/drivers/platform/x86/acer-wmi.c`
- Purpose: large multi-function Acer/Gateway/Packard Bell WMI driver covering rfkill, backlight, mail LED, hotkeys, accelerometer, gaming/turbo features, platform profile, and hwmon on supported models.
- Important symbols/config: multiple firmware interfaces (`AMW0`, `WMID`, `WMID_v2`, gaming `WMID_GUID4`), huge DMI quirk tables, module params (`mailled`, `brightness`, `threeg`, `force_series`, `force_caps`, `ec_raw_mode`, `cycle_gaming_thermal_profile`, `predator_v4`), and capability bitmask `ACER_CAP_*`.
- Integration role: chooses one firmware interface at init based on available WMI GUIDs and DMI quirks, optionally enables special EC/Launch Manager modes, installs a WMI notify handler (`ACERWMID_EVENT_GUID`), then registers a platform device/driver pair to expose LED/backlight/rfkill/platform-profile/hwmon integration.
- Dependencies: WMI core exported APIs, ACPI EC and video, input/sparse-keymap, rfkill, backlight, LED, hwmon, debugfs, `platform_profile`. Gaming and Predator v4 paths heavily use packed bitfield protocols over WMI methods.
- Risks: behavior is highly quirk- and firmware-dependent; several paths accept mixed ACPI return shapes (buffer vs integer) and translate weakly typed firmware data. Global singleton state (`interface`, rfkill devices, input devices, debugfs root) means the driver assumes one active Acer WMI context. Some control paths are best-effort and log warnings while continuing, which can leave partially enabled features.
- Study notes: read in layers: interface detection/init, generic `get_u32`/`set_u32`, event handling, then optional subsystems (rfkill/backlight/LED, Predator gaming, hwmon). The DMI and GUID gating logic is central: most of the driver is capability-driven once `interface->capability` is established.
