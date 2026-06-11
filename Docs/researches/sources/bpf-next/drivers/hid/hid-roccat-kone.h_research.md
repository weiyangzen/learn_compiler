# Research: sources/bpf-next/drivers/hid/hid-roccat-kone.h

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-kone.h`
Purpose: wire-format and cache-structure definitions for the original Kone protocol. It models profiles, button macros, lighting, settings, mouse event packets, and char-device reports.

Important symbols/configuration: `struct kone_profile` and `struct kone_settings` are large packed persistent blobs with checksums; `struct kone_mouse_event` defines the 12-byte interrupt packet including a `struct_group(wipe, ...)` region used by the runtime workaround; enums define button types, event kinds, commands, and polling rates. `struct kone_device` caches profiles/settings, runtime profile/DPI, last event, and firmware version.

Integration role and risks: this header is both protocol map and internal state schema for `hid-roccat-kone.c`. ABI sensitivity is high because sysfs binary files directly expose these layouts.

Study notes: the `struct_group(wipe, ...)` region matters because the driver zeroes it to suppress duplicate events on newer firmware.
