# Research: sources/bpf-next/drivers/hid/hid-roccat-kovaplus.c

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-kovaplus.c`
Purpose: Roccat Kova[+] driver with cached per-profile settings/buttons, current CPI/sensitivity/profile tracking, sysfs configuration, and char-device event forwarding. It reads all five profile datasets at init and updates runtime state from special reports.

Important symbols/configuration: `kovaplus_select_profile()` issues per-profile control writes; `kovaplus_get_profile_settings/buttons()` populate caches; `kovaplus_convert_event_cpi()` normalizes device CPI event values; sysfs exposes common profile/control blobs plus read-only `profileN_settings/buttons` selectors and text attrs for current profile/CPI/sensitivity/firmware. `kovaplus_keep_values_up_to_date()` updates caches from report type `PROFILE_1`, `CPI`, or `SENSITIVITY`, while `kovaplus_report_to_chrdev()` suppresses `PROFILE_2` and repackages other events. Dependencies are the common Roccat transport and `hid-roccat-kovaplus.h`.

Integration role and risks: it sits between the device’s profile-oriented protocol and userspace tooling, keeping enough cache to interpret later events. Risks are timing sensitivity during initialization (`wait = 70` ms to prevent freezes), profile numbering conversions, and partial semantic knowledge of report/button types.

Study notes: the explicit sleep-based initialization is the standout operational detail here.
