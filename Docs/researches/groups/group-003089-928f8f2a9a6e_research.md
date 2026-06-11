## `sources/bpf-next/drivers/platform/x86/lenovo/think-lmi.c`

Purpose: Lenovo Think LMI BIOS configuration WMI driver. It discovers supported BIOS/WMI capabilities, exposes BIOS settings and authentication controls through the firmware-attributes sysfs class, and translates sysfs writes into Lenovo WMI method/query calls.

Important symbols/configuration:
- Lenovo WMI GUID constants define the driver’s ABI surface to firmware: settings query/set/save, password operations, opcode interface, debug command, and certificate operations.
- `debug_support` module param gates exposure of the debug sysfs command even if firmware supports it.
- Global state is centralized in `static struct think_lmi tlmi_priv` plus `tlmi_mutex` for multi-step WMI transaction serialization.
- Error handling is string-based: `tlmi_errs[]`, `tlmi_errstr_to_err()`, `tlmi_extract_error()`.
- Core WMI helpers:
  - `tlmi_simple_call()` performs the BIOS method invocation and intentionally repeats it twice as a firmware compatibility workaround.
  - `tlmi_setting()` and `tlmi_get_bios_selections()` fetch current values and allowed selections.
  - `tlmi_get_pwd_settings()` reads password capability/state from a WMI buffer and tolerates platform-specific struct size differences.
- Sysfs auth path is built around `struct tlmi_pwd_setting`: password update, encoding/kbd language, HDD/NVMe index/level, certificate install/update/clear, signatures, thumbprints, cert-to-password conversion.
- Sysfs attribute path is built around `struct tlmi_attr_setting`: `display_name`, `current_value`, `possible_values`, `type`, plus global `pending_reboot` and `save_settings`.

Dependencies:
- Linux ACPI/WMI APIs: `wmi_evaluate_method`, `wmi_query_block`, `wmidev_block_query`, `wmi_has_guid`.
- Sysfs/kobject/kset infrastructure and `firmware_attributes_class`.
- DMI for serial retrieval during certificate clearing.
- Header-defined structures/enums in `think-lmi.h`.

Integration role:
- `tlmi_probe()` runs `tlmi_analyze()` to discover supported features and enumerate up to `TLMI_SETTINGS_COUNT` BIOS items, then `tlmi_sysfs_init()` publishes them under a `thinklmi` device with `attributes/` and `authentication/` subtrees.
- Supports multiple firmware auth modes:
  - legacy password save/set flow,
  - opcode-based flow for newer systems,
  - certificate-based flow, including ThinkCenter-specific GUID set.
- Tracks pending/save/reboot state so userspace can manage batched saves and reboot requirements.

Risks:
- String-heavy protocol formatting via `kasprintf()` is fragile; firmware expects exact comma/semicolon-delimited formats and case-sensitive setting/value names.
- State is global, not per-device; acceptable only if the driver is effectively singleton.
- `sprintf()` into fixed `pwd_type[8]` is safe only because current formatted tokens are short; future format expansion would be risky.
- `current_password_store()` uses `strscpy(setting->password, buf, setting->maxlen)`; truncation behavior depends on firmware max length and newline stripping occurs after copy.
- Several capability paths assume objects like `pwd_system` exist when certificate/opcode support is enabled; coupling between discovery logic and later sysfs visibility is tight.
- `pending_reboot_show()` uses `sprintf` instead of `sysfs_emit`, which is stylistically older than the rest of the file.

Study notes:
- The main behavioral split is legacy vs opcode vs certificate auth; trace `current_value_store()` and `new_password_store()` for the exact branching.
- ThinkCenter compatibility is explicit and limited to certificate GUID differences plus some input formatting.
- Enumeration handling is normalized for firmware-attributes by converting Lenovo’s comma-separated values to semicolon-separated strings.

## `sources/bpf-next/drivers/platform/x86/lenovo/think-lmi.h`

Purpose: Private header defining the driver’s limits, enums, wire-format-adjacent structs, and the main in-memory state container shared by the implementation.

Important symbols/configuration:
- Fixed limits:
  - `TLMI_SETTINGS_COUNT 256` caps BIOS item enumeration.
  - `TLMI_SETTINGS_MAXLEN 512`, `TLMI_PWD_BUFSIZE 129`, `TLMI_LANG_MAXLEN 4`, `TLMI_INDEX_MAX 32`.
- Enums:
  - `encoding_option` for ASCII vs scancode password encoding.
  - `level_option` for user vs master HDD/NVMe password roles.
  - `save_mode` models immediate save, bulk staging, and explicit save trigger.
- Certificate GUID indirection: `struct tlmi_cert_guids` abstracts platform-specific certificate method GUIDs.
- Password config layout:
  - `tlmi_pwdcfg_core` stores mode/state/min/max/encoding/keyboard support.
  - `tlmi_pwdcfg_ext` stores per-device HDD/NVMe password bitmaps.
  - `tlmi_pwdcfg` combines both.
- Exposed runtime objects:
  - `tlmi_pwd_setting` backs each authentication sysfs node and stores credentials, encoding, certificate state, signatures, device index, and level.
  - `tlmi_attr_setting` backs each BIOS setting sysfs node and stores WMI index, canonical name, sysfs-safe display name, and possible values.
  - `think_lmi` is the driver-global capability/state object, including feature booleans, save/reboot flags, sysfs containers, enumerated settings, password objects, and selected cert GUID table.

Dependencies:
- Pulls in Linux `types.h` and `wmi.h`; relies on kernel object model types such as `kobject`, `device`, `kset`, and `wmi_device`.

Integration role:
- This header defines the contract between firmware discovery in `think-lmi.c` and sysfs exposure. It also encodes assumptions about firmware buffer layout (`tlmi_pwdcfg_*`) and platform capability switching (`cert_guid`, `thinkcenter_mode`, feature booleans).

Risks:
- Fixed-size buffers and counts are central to safety; mismatches with firmware-reported lengths require careful clamping in the `.c` file.
- `think_lmi` being global and stateful increases coupling between discovery, sysfs lifecycle, and runtime mutation.
- `TLMI_LANG_MAXLEN` is small, so keyboard language handling assumes very short codes.

Study notes:
- The most important structs to keep in mind while reading the implementation are `tlmi_pwd_setting`, `tlmi_attr_setting`, and `think_lmi`.
- `tlmi_pwdcfg_core`/`ext` are effectively the firmware-facing data layout definitions; the `.c` file’s buffer-size compatibility logic depends on them.
