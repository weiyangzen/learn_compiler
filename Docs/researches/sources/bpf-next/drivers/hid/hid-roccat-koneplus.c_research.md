# Research: sources/bpf-next/drivers/hid/hid-roccat-koneplus.c

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-koneplus.c`
Purpose: driver for Roccat Kone[+]/KoneXTD, using the newer common Roccat transport. It exposes control/info/sensor/TCU/profile data via sysfs and forwards special button reports to userspace, while caching the active profile.

Important symbols/configuration: `koneplus_send_control()` selects per-profile views; local macros generate many bin attributes; profile-specific read-only attrs (`profileN_settings`, `profileN_buttons`) first issue a control-select request, then read the common data command; `actual_profile`/`startup_profile` sysfs setters both call `koneplus_set_actual_profile()` and emit a `koneplus_roccat_report`; `koneplus_keep_values_up_to_date()` watches button report type `PROFILE`. Dependencies are the Roccat common helper layer and protocol constants from `hid-roccat-koneplus.h`.

Integration role and risks: this is a management/event sidecar for the mouse interface while normal HID mouse input continues normally. Risks are profile index conventions (`0-4` internally, `1-5` on reports/sysfs presentation), control-request sequencing before reads, and dependence on opaque binary blobs for configuration.

Study notes: unlike original Kone, most transport complexity is delegated to `hid-roccat-common.c`; the interesting logic is profile selection and event translation.
