# Research: sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-dmi-quirks.c

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-dmi-quirks.c`
- Purpose: supplies platform-specific descriptor overrides and extra HID quirks when firmware/DMI data is broken.
- Important symbols: `struct i2c_hid_desc_override`; large static `sipodev_desc` contains both a synthetic I2C HID descriptor and a full report descriptor blob for `SYNA3602:00`.
- Integration role: `i2c_hid_core.c` calls `i2c_hid_get_dmi_i2c_hid_desc_override()`, `i2c_hid_get_dmi_hid_report_desc_override()`, and `i2c_hid_get_dmi_quirks()` during probe/parse.
- Dependencies: DMI matching, HID IDs/quirks, shared `struct i2c_hid_desc` declaration from `i2c-hid.h`.
- Risks: matching is global DMI-first, then filtered by `i2c_name`; if naming changes, the override silently stops applying. The hardcoded descriptor blobs are opaque and costly to validate or update.
- Study notes: separate the two tables mentally: one replaces broken descriptors on specific laptops, the other adds system-specific HID quirks for otherwise normal devices.
