# Research: sources/bpf-next/drivers/hid/wacom_wac.h

Source group: `group-001873-b8db902c8944`
Grouped report: `Docs/researches/groups/group-001873-b8db902c8944_research.md`

## `sources/bpf-next/drivers/hid/wacom_wac.h`
Purpose: shared ABI/config header for the Wacom driver implementation. It defines report IDs, packet sizes, device/quirk enums, HID usage constants, classification macros, and the state structs consumed by `wacom_wac.c`.

Important symbols/configuration: packet/report constants like `WACOM_PKGLEN_*` and `WACOM_REPORT_*`; device IDs such as `STYLUS_DEVICE_ID` and `PAD_DEVICE_ID`; quirk bits `WACOM_QUIRK_*`; device type bits `WACOM_DEVICETYPE_*`; field classifiers `WACOM_BATTERY_USAGE`, `WACOM_PAD_FIELD`, `WACOM_PEN_FIELD`, `WACOM_FINGER_FIELD`, `WACOM_DIRECT_DEVICE`; enums for model families; main structs `wacom_features`, `wacom_shared`, `hid_data`, `wacom_remote_work_data`, `wacom_wac`.

Dependencies: Linux HID/types/kfifo headers and many kernel input/HID constants used in macros. Several fields imply contracts with other source files, especially `wacom.h` and worker/LED code not shown here.

Integration role: this header is the schema tying together probe-time feature selection, runtime report parsing, and cross-interface shared state. `wacom_features` entries in `wacom_wac.c` are instances of the layout defined here, and HID-generic classification depends on the usage macros here.

Risks: many flags and usage constants are overloaded into behavior branches; changing a macro or struct field meaning can silently break multiple report paths. `hid_data` is especially delicate because it accumulates per-report transient state across pen/pad/touch handlers.

Study notes: treat this as the decoder contract. Understanding `wacom_features` fields and the field-classifier macros makes the much larger `.c` file easier to follow.
