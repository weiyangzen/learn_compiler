# Research: sources/bpf-next/drivers/hid/hid-roccat-kone.c

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-kone.c`
Purpose: full-featured driver for the original Roccat Kone mouse, including cached settings/profiles, sysfs programming, TCU calibration control, and special-event forwarding. It handles both persistent configuration and runtime profile/DPI tracking.

Important symbols/configuration: low-level USB helpers `kone_receive()/send()` use custom `usb_control_msg` requests; `kone_get/set_settings()` and `kone_get/set_profile()` implement the device protocol; `kone_set_settings_checksum()` maintains the on-device checksum; sysfs exposes cached `settings`, five `profileN` blobs, actual DPI/profile, weight, firmware version, TCU, and startup profile; `kone_init_specials()` only attaches advanced behavior to the mouse interface. Runtime events are processed in `kone_raw_event()`, with `kone_keep_values_up_to_date()` and `kone_report_to_chrdev()` updating cached profile/DPI and forwarding OSD/macro events.

Integration role and risks: compared with the later Roccat drivers, this one contains more bespoke protocol handling and more cached state because the mouse protocol is less uniform. Risks are protocol fragility, checksum dependence, firmware-version-specific event quirks, and heavy trust in fixed struct layouts for on-device settings.

Study notes: `kone_check_write()` and the TCU calibration path are central to understanding why this driver needs sleeps, rereads, and explicit cache repair.
