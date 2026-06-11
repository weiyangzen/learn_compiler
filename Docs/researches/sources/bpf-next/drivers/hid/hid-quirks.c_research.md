# Research: sources/bpf-next/drivers/hid/hid-quirks.c

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-quirks.c`
Purpose: central HID policy table and lookup layer for the HID core. It classifies devices into static quirks (`hid_quirks`), “special driver exists” matches (`hid_have_special_driver`), full ignore lists (`hid_ignore_list`), and mouse-interface-only ignore matches (`hid_mouse_ignore_list`), then merges those with runtime-added quirks.

Important symbols/configuration: `hid_ignore()` handles hardcoded vendor/product exceptions plus ELAN/Jabra/NCR special cases; `hid_lookup_quirk()` is the exported resolver; dynamic quirks live in `dquirks_list` guarded by `dquirks_lock` and are managed by `hid_modify_dquirk()`, `hid_quirks_init()`, and `hid_quirks_exit()`. Dependencies are the HID core match helpers (`hid_match_id`, `hid_match_one_id`), kernel list/mutex APIs, and ELAN ACPI IDs from `linux/input/elan-i2c-ids.h`.

Integration role and risks: this file decides whether a device is ignored, needs polling, skips init reports, or should defer to a specialized HID driver, so mistakes here change bind behavior system-wide. Risks are table drift, overlapping IDs, and subtle precedence rules: dynamic quirks override static lookup, `initial_quirks` are preserved, and ignore logic also depends on runtime fields like `name`, `version`, `type`, and `uniq`.

Study notes: the large ID tables are data-driven dispatch; the real logic is in the precedence chain and vendor-specific escape hatches. The ELAN and Jabra branches are good examples of matching on more than vendor/product.
