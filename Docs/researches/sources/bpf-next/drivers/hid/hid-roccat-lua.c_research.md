# Research: sources/bpf-next/drivers/hid/hid-roccat-lua.c

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-lua.c`
Purpose: very small Roccat Lua driver exposing only a single vendor control binary sysfs file. It has no custom event forwarding and no char-device integration.

Important symbols/configuration: `lua_sysfs_read()/write()` wrap `roccat_common2_receive()/send()` under `lua->lua_lock`; `LUA_BIN_ATTRIBUTE_RW(control, CONTROL)` generates `/sys/.../control`; `lua_init_specials()` allocates `struct lua_device` and installs the sysfs file directly on the USB interface kobject. Dependencies are HID, USB interface sysfs helpers, and `hid-roccat-common`.

Integration role and risks: unlike other Roccat drivers here, it uses a direct sysfs bin file on the interface device instead of a class-based Roccat char device. Risks are the simplified write path using `roccat_common2_send()` without post-write status checking and the different `kobj` traversal shape (`kobj_to_dev(kobj)` rather than `parent->parent`).

Study notes: this file is a useful contrast with the larger Roccat drivers because it shows the minimum needed for configuration-only support.
