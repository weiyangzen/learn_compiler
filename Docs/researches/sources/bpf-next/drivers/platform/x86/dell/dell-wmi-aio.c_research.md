# Research: sources/bpf-next/drivers/platform/x86/dell/dell-wmi-aio.c

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/dell-wmi-aio.c`
Purpose: minimal WMI hotkey driver for Dell All-In-One systems, exposing volume/display/brightness keys through the input subsystem. Important symbols are the GUID list, `struct dell_wmi_event`, the sparse keymap, `dell_wmi_aio_event_check()`, and `dell_wmi_aio_notify()`, which accepts either integer scancodes or vendor buffers. Dependencies are ACPI/WMI notification APIs and `input`/`sparse-keymap`; the driver is module-init based rather than a `wmi_driver`. Integration role is straightforward: detect one supported WMI GUID, create one global input device, then install a notify handler on that GUID. Risks/study notes: uses a global `dell_wmi_aio_input_dev`, so multi-device cases are not modeled; buffer parsing is intentionally permissive for broken firmware; exit path re-finds the GUID instead of storing it.
