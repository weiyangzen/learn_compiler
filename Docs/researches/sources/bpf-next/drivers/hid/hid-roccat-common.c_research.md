# Research: sources/bpf-next/drivers/hid/hid-roccat-common.c

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-common.c`
Purpose: shared Roccat USB HID helpers for feature report I/O, write-status polling, simple device-state init, and generic sysfs binary read/write handlers. It is the reusable transport layer used by many Roccat drivers in this subset.

Important symbols/configuration: `roccat_common2_receive()` and `roccat_common2_send()` wrap HID class control transfers; `roccat_common2_send_with_status()` waits for `ROCCAT_COMMON_COMMAND_CONTROL` to report success through `roccat_common2_receive_control_status()`; `roccat_common2_sysfs_read()/write()` implement the common `kobj -> hid drvdata -> usb_dev` traversal and locking pattern. Dependencies are USB control messaging, HID report request constants, sleeps, and mutexes.

Integration role and risks: every Roccat driver using the common macros depends on these helpers for wire-level correctness and serialization. Risks are full-buffer copies regardless of short transfer length, fixed delay-based polling, and transport assumptions that all devices use feature-report semantics plus the same “control status” protocol.

Study notes: if a Roccat sysfs operation misbehaves, this file is the first place to inspect before the device-specific driver.
