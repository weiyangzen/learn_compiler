# Research: sources/bpf-next/drivers/hid/hid-roccat-isku.h

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-isku.h`
Purpose: protocol definitions for Isku feature reports, report sizes, command IDs, button report format, and device-local cached state.

Important symbols/configuration: size constants define the sysfs ABI, notably `ISKU_SIZE_MACRO = 0x823`; `enum isku_commands` maps command numbers; `struct isku_actual_profile`, `struct isku_report_button`, and `struct isku_roccat_report` define USB and char-device payloads; `struct isku_device` holds char-dev registration, lock, and active profile cache.

Integration role and risks: this header is the authoritative layout contract for `hid-roccat-isku.c`. Risk is sparse semantic naming for several commands and the large opaque buffers, which makes compatibility debugging dependent on device behavior rather than self-describing structs.

Study notes: size/command constants are the key data to cross-check when analyzing sysfs writes.
