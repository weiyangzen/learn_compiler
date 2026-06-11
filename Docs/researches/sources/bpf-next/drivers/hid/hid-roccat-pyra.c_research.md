# Research: sources/bpf-next/drivers/hid/hid-roccat-pyra.c

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-pyra.c`
Purpose: Roccat Pyra wired/wireless mouse driver with cached profile settings, settings sysfs, profile/button sysfs, and special-event forwarding. It tracks current profile and CPI and emits userspace events for profile/CPI/macro-like actions.

Important symbols/configuration: `pyra_send_control()` selects per-profile views; `pyra_get_settings()`/`pyra_set_settings()` manage the startup-profile settings blob; `pyra_sysfs_write_settings()` updates device settings, refreshes cached active profile, and emits a profile report; profile-specific bin attrs use control-select then read common commands; `pyra_keep_values_up_to_date()` watches profile/CPI special reports, and `pyra_report_to_chrdev()` only forwards press events for macro/shortcut/quicklaunch types. Dependencies are the Roccat common transport and the protocol header.

Integration role and risks: this driver provides both persistent configuration and runtime side-channel reporting while leaving normal HID mouse behavior intact. Risks are mixed profile numbering (`0-4` internal, `1-5` on reports), hand-maintained cache consistency, and a likely typo in `PYRA_BIN_ATTRIBUTE_R` (`.size_new` instead of `.size`), though that macro is not used in this file.

Study notes: this file shows the same Roccat pattern as Kova/KonePlus but with an extra writable `settings` blob that drives active-profile state.
