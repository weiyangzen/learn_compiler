## `sources/bpf-next/drivers/platform/x86/hdaps.c`
- Purpose: legacy ThinkPad HDAPS platform driver for an ISA/I/O-port accelerometer; exposes sensor readings via sysfs and as a polled `input` absolute device.
- Important symbols/config: hard-coded port map at `0x1600-0x162f`; refresh handshake helpers `__device_refresh[_sync]`, `__device_complete`; calibration state `rest_x/rest_y`; invert mask `hdaps_invert`; DMI whitelist with per-model axis inversion; module param `invert`.
- Dependencies/integration: uses raw port I/O (`inb/inw/outb`), `platform_driver` + synthetic `platform_device`, input polling (`input_setup_polling`), sysfs attribute group, DMI gating, PM resume re-init, and exclusive `request_region()`.
- Risks/study notes: protocol is reverse-engineered and timing-sensitive (`udelay`, latch polling); many magic values/ports are unexplained; several sysfs paths use plain `sprintf`; `hdaps_invert_store()` recalibrates without holding `hdaps_mtx`; only whitelisted systems load unless forced by code changes elsewhere.

## `sources/bpf-next/drivers/platform/x86/hp/Kconfig`
- Purpose: Kconfig menu for HP-specific x86 platform drivers.
- Important symbols/config: `X86_PLATFORM_DRIVERS_HP` gates the submenu; selectable drivers are `HP_ACCEL`, `HP_WMI`, `TC1100_WMI`, `HP_BIOSCFG`.
- Dependencies/integration: expresses subsystem requirements and selects shared kernel facilities, notably `SENSORS_LIS3LV02D`, LEDs, `POWER_SUPPLY`, `INPUT_SPARSEKMAP`, `ACPI_PLATFORM_PROFILE`, `HWMON`, `FW_ATTR_CLASS`, and `NLS`.
- Risks/study notes: `default m` means these tend to build as modules by default; `HP_BIOSCFG` is intentionally WMI-only and targets newer HP firmware-management flows, distinct from `hp-wmi`.

## `sources/bpf-next/drivers/platform/x86/hp/Makefile`
- Purpose: build wiring for HP platform drivers.
- Important symbols/config: maps `CONFIG_HP_ACCEL`, `CONFIG_HP_WMI`, `CONFIG_TC1100_WMI`, and `CONFIG_HP_BIOSCFG` to `hp_accel.o`, `hp-wmi.o`, `tc1100-wmi.o`, and the `hp-bioscfg/` subdir.
- Dependencies/integration: this is the top-level aggregation point tying Kconfig selections to concrete objects/subdirectories.
- Risks/study notes: `hp-bioscfg` is compiled as a composite submodule, so most of its internal structure lives below this Makefile.

## `sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/Makefile`
- Purpose: composes the `hp-bioscfg` module from multiple source files.
- Important symbols/config: `hp-bioscfg-y` includes `bioscfg.o`, `biosattr-interface.o`, per-attribute parsers, Secure Platform (`spmobj-attributes.o`), and Sure Start support.
- Dependencies/integration: declares the module as a multi-object WMI/firmware-attributes driver rather than a single translation unit.
- Risks/study notes: missing object list entries would silently drop feature areas; this file also shows module boundaries for code reading.

## `sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/biosattr-interface.c`
- Purpose: low-level WMI transport and BIOS-setting write path for `hp-bioscfg`.
- Important symbols/config: `struct bios_args` flex buffer; `hp_set_attribute()` builds UTF-16 name/value/auth payloads; `hp_wmi_perform_query()` wraps `wmi_evaluate_method()` with dynamic input sizing and `mid` selection; `hp_wmi_set_bios_setting()` targets `HP_WMI_SET_BIOS_SETTING_GUID`.
- Dependencies/integration: depends on shared driver state `bioscfg_drv`, password/SPM helpers from other `hp-bioscfg` files, ACPI/WMI buffer conventions, and UTF conversion helpers from `bioscfg.c`.
- Risks/study notes: write path serializes on `bioscfg_drv.mutex`; positive BIOS return codes are normalized by `hp_wmi_error_and_message()`; output copies use `memcpy_and_pad()`, so callers must pass correct `outsize`; probe/remove for the WMI driver are effectively no-ops beyond mutex touch.

## `sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/bioscfg.c`
- Purpose: core module initialization, shared parsing helpers, sysfs-topology setup, and lifecycle management for HP BIOS attributes.
- Important symbols/config: global `bioscfg_drv`; buffer decoders `hp_get_integer_from_buffer()`, `hp_get_string_from_buffer()`, `hp_get_common_data_from_buffer()`; error mapper `hp_wmi_error_and_message()`; dynamic attribute creation in `hp_init_bios_attributes()` and `hp_add_other_attributes()`.
- Dependencies/integration: creates a device under `firmware_attributes_class`, with `attributes/` and `authentication/` ksets; drives all per-type modules through function pointers/prototypes in `bioscfg.h`; checks for both BIOS query and BIOS set GUIDs before loading.
- Risks/study notes: parsers assume vendor-defined buffer/package layouts and do best-effort continuation on partial failures; `hp_init()` logs population failures but still returns success after many errors; `hp_init_bios_buffer_attribute()` has an unused/free’d `str_value`, suggesting stale code; sysfs object lifetime is manual and spread across modules.

## `sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/bioscfg.h`
- Purpose: shared ABI/header for the `hp-bioscfg` module family.
- Important symbols/config: GUID constants, WMI command enums, BIOS error codes, per-attribute data structs (`string_data`, `integer_data`, `enumeration_data`, `ordered_list_data`, `password_data`, `secure_platform_data`), and global `bioscfg_priv`.
- Dependencies/integration: centralizes prototypes for all sibling `.c` files and provides macro generators for sysfs show/store boilerplate and instance lookup.
- Risks/study notes: macro-heavy design hides cross-file dependencies such as required `validate_*_input()` and `update_*_value()` symbols; buffer-size constants cap what firmware data is retained, so oversized BIOS content is truncated rather than fully represented.

## `sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/enum-attributes.c`
- Purpose: enumeration-type BIOS attribute parser and sysfs frontend.
- Important symbols/config: `GET_INSTANCE_ID(enumeration)`; writable `current_value`; read-only `possible_values`; parsers for ACPI package and binary-buffer formats; size cap `MAX_VALUES_SIZE`.
- Dependencies/integration: stores parsed instances in `bioscfg_drv.enumeration_data`, uses common buffer helpers, creates per-attribute sysfs groups, and delegates actual BIOS writes through the generic macro-generated store path.
- Risks/study notes: package parser tolerates malformed firmware by clipping counts and skipping unsupported types; write validation only checks membership in parsed `possible_values`; comments note omitted firmware elements when sizes are zero, which drives the `eloc++` alignment logic.

## `sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/int-attributes.c`
- Purpose: integer-type BIOS attribute parser and sysfs frontend.
- Important symbols/config: writable `current_value` plus `lower_bound`, `upper_bound`, `scalar_increment`; `validate_integer_input()` enforces bounds; package and buffer parsers fill `bioscfg_drv.integer_data`.
- Dependencies/integration: built on common parsing helpers and macro-generated sysfs plumbing from `bioscfg.h`; integrates with generic attribute write flow in `ATTRIBUTE_PROPERTY_STORE`.
- Risks/study notes: write validation ignores `scalar_increment`, so step-size constraints are not enforced in software; buffer parser allocates a temporary string to parse integer text from BIOS; package parser continues on some conversion errors instead of failing the whole attribute.

## `sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/order-list-attributes.c`
- Purpose: ordered-list BIOS attribute support with sysfs presentation and writeback normalization.
- Important symbols/config: `replace_char_str()` converts firmware comma separators to sysfs semicolons and back; `elements` exposes parsed list choices; package/buffer parsers populate `ordered_list_data`.
- Dependencies/integration: follows the same per-instance sysfs pattern as other attribute modules and relies on generic writeback via attribute macros.
- Risks/study notes: validation is intentionally minimal and punts semantic checking to BIOS; package parsing of `ORD_LIST_ELEMENTS` is awkward because it re-converts split data and repurposes `str_value`/`tmpstr`, making this one of the easier places for malformed firmware to confuse parsing.

## `sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/passwdobj-attributes.c`
- Purpose: password-object attribute handling, including in-memory credential staging for BIOS writes.
- Important symbols/config: `hp_clear_all_credentials()`, `hp_get_password_instance_for_type()`, per-instance stores for `current_password` and `new_password`, role/mechanism exposure, encoding list parsing.
- Dependencies/integration: `hp_set_attribute()` in `biosattr-interface.c` reads `current_password` or `spm_data.auth_token` from this module’s state; sysfs lives under the authentication tree.
- Risks/study notes: `new_password_store()` passes `true` to `store_password_instance()`, so it writes into `current_password` rather than `new_password`; credentials are kept in kernel memory until cleared, though explicit zeroing exists for password buffers; package/buffer parsers again clip oversized encoding counts.

## `sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/spmobj-attributes.c`
- Purpose: Secure Platform Management (SPM) sysfs support for key provisioning, auth tokens, and status reporting.
- Important symbols/config: security-buffer helpers `hp_calculate_security_buffer()` / `hp_populate_security_buffer()`; WMI query types `HPWMI_SECUREPLATFORM_*`; sysfs files for `signing_key`, `endorsement_key`, `auth_token`, `status`, `key_mechanism`, `is_enabled`.
- Dependencies/integration: shares the generic WMI transport; `auth_token` is consumed by `hp_set_attribute()` when present; status queries populate `bioscfg_drv.spm_data`.
- Risks/study notes: status output is JSON-like text manually formatted into sysfs, not structured ABI; `auth_token_store()`/key stores keep user payloads verbatim and rely on later cleanup; `status_show()` prints raw modulus bytes as decimal strings, not base64 despite the comment.

## `sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/string-attributes.c`
- Purpose: string-type BIOS attribute parser and sysfs frontend.
- Important symbols/config: `validate_string_input()` enforces min/max length; per-instance files expose `current_value`, `min_length`, `max_length`, `display_name`, and `type`.
- Dependencies/integration: another consumer of common parsing helpers and generic store macro; parsed instances live in `bioscfg_drv.string_data`.
- Risks/study notes: read-only policy is enforced before BIOS write; package parsing skips malformed prerequisite entries rather than aborting; comments and disabled code show a previously considered per-attribute language-code file that is now replaced by the shared `common_display_langcode`.

## `sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/surestart-attributes.c`
- Purpose: exposes HP Sure Start audit-log information through sysfs.
- Important symbols/config: WMI query types `HPWMI_SURESTART_GET_LOG_COUNT` and `HPWMI_SURESTART_GET_LOG`; files `audit_log_entry_count` and `audit_log_entries`; fixed `LOG_ENTRY_SIZE` 16 and `LOG_MAX_ENTRIES` 254.
- Dependencies/integration: uses the common WMI transport and attaches a sysfs group to the special Sure Start kobject created by `bioscfg.c`.
- Risks/study notes: the driver reads 128-byte records but only exposes the first 16 bytes of each; total output must fit a sysfs page, otherwise reads fail with `-EIO`; returned log entries are opaque binary blobs, not decoded events.

## `sources/bpf-next/drivers/platform/x86/hp/hp-wmi.c`
- Purpose: large HP WMI multifunction driver covering hotkeys, rfkill, platform profiles, hwmon fan control, dock/tablet state, camera shutter switch, and some sysfs telemetry.
- Important symbols/config: dual GUID support (`HPWMI_EVENT_GUID`, `HPWMI_BIOS_GUID`); generic `hp_wmi_perform_query()` transport; thermal-profile tables for Omen/Victus/Victus S boards; `platform_profile_*` ops; hwmon `pwm`/fan support with keep-alive work; rfkill v1/v2 paths; sysfs attrs `display`, `hddtemp`, `als`, `dock`, `tablet`, `postcode`.
- Dependencies/integration: heavily uses ACPI/WMI, EC I/O, input/sparse-keymap, rfkill, platform_profile, hwmon, power-supply ACPI notifications, and a synthetic `platform_device`/`platform_driver` pair.
- Risks/study notes: board-specific DMI tables are central to behavior selection; many firmware interfaces are model-quirky and actively reassert settings after BIOS/EC timeouts; `zero_insize_support` probes firmware calling convention; this file duplicates some HP BIOS/WMI transport concepts also used by `hp-bioscfg`, but as a separate subsystem.

## `sources/bpf-next/drivers/platform/x86/hp/hp_accel.c`
- Purpose: HP accelerometer glue driver that binds ACPI-exposed LIS3LV02D hardware to the generic `lis3lv02d` core and an HDD-protection LED.
- Important symbols/config: ACPI IDs `HPQ0004/HPQ6000/HPQ6007`; ACPI methods `ALRD`, `ALWR`, `ALED`; many DMI axis-conversion tables; `hp_accel_i8042_filter()` strips accelerometer scancodes from the keyboard stream.
- Dependencies/integration: depends on `misc/lis3lv02d` core APIs, ACPI companion device, i8042 filter hooks, LED class, platform driver PM callbacks.
- Risks/study notes: correct axis mapping is DMI-dependent and defaults if unknown; the keyboard-bus filter is HPQ6000-specific and stateful on `0xe0` prefixes; driver cleanup must undo both the core init and the i8042 filter.

## `sources/bpf-next/drivers/platform/x86/hp/tc1100-wmi.c`
- Purpose: minimal WMI extras driver for HP Compaq TC1100 tablet wireless and jog-dial state.
- Important symbols/config: single GUID `C364AC71-36DB-495A-8494-B439D472A505`; instance IDs `1` and `2`; sysfs attrs `wireless` and `jogdial`; suspend/resume caches and restores both values.
- Dependencies/integration: uses `wmi_query_block()` / `wmi_set_block()` directly, plus a synthetic `platform_device` and `platform_driver_probe()`.
- Risks/study notes: sysfs show path returns `"Read error\n"` text instead of errno on failures; uses deprecated-style permission macros (`S_IRUGO`, `S_IWUSR`) and `simple_strtoul`; logic is intentionally tiny and device-specific.

## `sources/bpf-next/drivers/platform/x86/huawei-wmi.c`
- Purpose: Huawei laptop extras driver for hotkeys, mic-mute LED, Fn-lock, battery charge thresholds, and debugfs WMI experimentation.
- Important symbols/config: modern HWMI GUIDs plus legacy WMI0 GUIDs; `huawei_wmi_cmd()` handles either package or `0x104`-byte buffer responses and retries failed commands once; DMI quirks for battery reset, EC-based micmute, brightness reporting; sysfs for battery thresholds and `fn_lock_state`.
- Dependencies/integration: uses WMI/ACPI, sparse-keymap input, LED class, `acpi_battery_hook`, debugfs, DMI quirking, and a synthetic `platform_device`.
- Risks/study notes: response parsing is vendor-format-specific and intentionally tolerant; debugfs exposes raw arbitrary HWMI calls, useful for reverse engineering but not a stable ABI; some models require an EC fallback path for mic-mute LED rather than WMI.

## `sources/bpf-next/drivers/platform/x86/ibm_rtl.c`
- Purpose: IBM Premium Real Time Mode driver that discovers an `_RTL_` table in the EBDA and toggles firmware real-time mode through I/O or MMIO command registers.
- Important symbols/config: module params `force` and `debug`; packed `struct ibm_rtl_table`; signature scan over EBDA; `ibm_rtl_write()` issues enter/exit commands and polls `command`/`command_status`; sysfs bus `ibm_rtl` with `version` and writable `state`.
- Dependencies/integration: requires legacy BIOS/EBDA access (`get_bios_ebda()`), optional DMI gating, `ioremap`/`ioport_map`, and a custom subsystem bus for sysfs exposure.
- Risks/study notes: explicitly disabled on EFI unless forced; relies on firmware-populated EBDA contents and platform-dependent command granularity/address type; driver exit forces mode back to non-PRTM to avoid leaving firmware in SMI-free mode.
