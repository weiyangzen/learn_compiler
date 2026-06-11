# Research: sources/bpf-next/drivers/platform/x86/lenovo/think-lmi.c

Source group: `group-003089-928f8f2a9a6e`
Grouped report: `Docs/researches/groups/group-003089-928f8f2a9a6e_research.md`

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
