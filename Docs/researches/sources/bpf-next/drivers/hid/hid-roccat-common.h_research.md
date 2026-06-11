# Research: sources/bpf-next/drivers/hid/hid-roccat-common.h

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-common.h`
Purpose: shared declarations and macro generators for Roccat common transport and sysfs glue. It standardizes command/status structs and code generation for binary sysfs attributes.

Important symbols/configuration: `struct roccat_common2_control` is the control-status wire struct; `struct roccat_common2_device` is the minimal common runtime state; macros such as `ROCCAT_COMMON2_SYSFS_RW` and `ROCCAT_COMMON2_BIN_ATTRIBUTE_RW` emit bin-attribute boilerplate with fixed mode/size/command bindings. Dependencies are USB/types plus the implementation in `hid-roccat-common.c`.

Integration role and risks: this header is the template engine for several later Roccat drivers, reducing duplication but also encoding conventions like exact sysfs permissions and handler signatures. Risk is macro opacity: generated code hides per-device behavior and can make subtle bugs harder to spot.

Study notes: compare this header with hand-rolled macro sets in `isku`, `koneplus`, `kovaplus`, and `pyra` to see the evolution from device-specific to shared patterns.
