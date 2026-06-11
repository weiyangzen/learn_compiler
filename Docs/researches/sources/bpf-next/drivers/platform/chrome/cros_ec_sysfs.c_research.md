# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_sysfs.c

Source group: `group-003071-909df1dff46b`
Grouped report: `Docs/researches/groups/group-003071-909df1dff46b_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_sysfs.c`
- Purpose: exports selected EC management and inspection functions through sysfs attributes.
- Important symbols: `reboot_show/store`, `version_show`, `flashinfo_show`, `kb_wake_angle_show/store`, `usbpdmuxinfo_show`, and `ap_mode_entry_show`; `cros_ec_ctrl_visible()` hides attributes based on runtime EC capability and platform identity.
- Dependencies/configuration: uses `struct cros_ec_dev` from parent platform data; command traffic goes through `cros_ec_cmd_xfer_status()` or `cros_ec_cmd()`; visibility of USB-PD-related attributes is gated on `ec_platform->ec_name == CROS_EC_DEV_NAME`.
- Integration role: user-facing control surface layered on top of the EC protocol helpers, attached as a sysfs group to `ec_dev->class_dev.kobj`.
- Risks: `reboot_store()` tokenizes loosely and accepts multiple words, with the last non-flag command winning; many show functions degrade partial failures into mixed success/error text instead of a single errno; `usbpdmuxinfo_show()` returns `-EIO` if all per-port queries fail.
- Study notes: `kb_wake_angle` exists only when sensor discovery set `has_kb_wake_angle`. The file demonstrates how higher-level consumers build small request structs directly on top of `cros_ec_cmd()` helpers.
