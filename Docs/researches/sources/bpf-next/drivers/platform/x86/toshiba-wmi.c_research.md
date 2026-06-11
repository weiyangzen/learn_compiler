# Research: sources/bpf-next/drivers/platform/x86/toshiba-wmi.c

Source group: `group-003092-ca4cf6561089`
Grouped report: `Docs/researches/groups/group-003092-ca4cf6561089_research.md`

## `sources/bpf-next/drivers/platform/x86/toshiba-wmi.c`
- Purpose: minimal Toshiba WMI hotkey skeleton for GUID `59142400-C6A3-40FA-BADB-8A2652834100`.
- Important symbols/configuration: global `toshiba_wmi_input_dev`, empty `toshiba_wmi_keymap[]`, DMI gate for `TOSHIBA` vendor, and WMI alias `MODULE_ALIAS("wmi:...")`.
- Integration role: module init checks both WMI GUID presence and DMI vendor, allocates an input device, installs a WMI notify handler, and registers sparse-keymap input; module exit removes the notifier and unregisters the device.
- Event handling: `toshiba_wmi_notify()` currently only logs unknown ACPI object types and does not decode or emit any input events.
- Dependencies: WMI notifier API, sparse-keymap input layer, DMI matching, and ACPI object transport.
- Risks/study notes: this is explicitly incomplete; keymap is empty, notify handler has no parsing, and its presence matters mostly because `toshiba_acpi.c` disables its own hotkey path when this WMI GUID exists.
